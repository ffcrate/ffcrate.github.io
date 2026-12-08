# Estructura del proyecto

Empieza con un paquete Rust. Separa las pantallas compartidas, las reglas de negocio y los puntos de entrada cuando tengan usos distintos.

## Cuándo añadir un paquete {#where-to-put-repository-boundaries}

Si tienes un solo ejecutable, deja el punto de entrada en `src/main.rs` y cada pantalla en un módulo como `src/orders/`. Pon los recursos en `assets/` y las pruebas de integración en `tests/`.

Si añades otro entorno o una herramienta con punto de entrada propio, crea un paquete en el mismo espacio de trabajo de Cargo. Los miembros comparten `Cargo.lock`. Declara versiones y rutas comunes en `[workspace.dependencies]` y activa las características que necesita cada entorno. [Espacios de trabajo de Cargo](https://doc.rust-lang.org/cargo/reference/workspaces.html)

Coloca Storybook, ejemplos y herramientas junto a la API que usan. Si la aplicación y el SDK se publican por separado, fija la versión del SDK en la aplicación. Para desarrollar con una copia local, usa una dependencia `path` de Cargo.

## Develop in parallel Git worktrees {#worktrees}

Give each worktree its own Cargo target and build directories. Cargo already shares downloaded registry and Git sources through `CARGO_HOME`. The `target` directory holds compiled objects and libraries for your workspace and its dependencies, incremental state, tests, executables and debugging symbols. On macOS, the default `unpacked` debugging format also keeps object files for the debugger. Features, platforms and profiles can produce additional copies. Sharing the compiler output directory can make a build in one worktree reuse stale code from another. [Cargo build cache](https://doc.rust-lang.org/cargo/reference/build-cache.html) · [Cargo debug information](https://doc.rust-lang.org/cargo/reference/profiles.html#split-debuginfo) · [Cargo worktree freshness issue](https://github.com/rust-lang/cargo/issues/12516)

For `ffcrate = { path = "../ffcrate" }`, resolve that sibling in each worktree. From an application checkout with a sibling SDK, run the following in a POSIX shell.

```sh
sdk=$(cd ../ffcrate && pwd -P)
mkdir -p ../feature-a
git worktree add -b feature-a ../feature-a/app
ln -s "$sdk" ../feature-a/ffcrate
cd ../feature-a/app
```

Keep the shared SDK checkout at a fixed revision during app-only work. When a branch changes the SDK, give that branch its own SDK checkout at the sibling path.

Uso `cargo check` in worktrees where you only need compiler feedback. It writes metadata and builds tools needed at compile time. Build, run and link tests in the worktrees that need executables.

```sh
CARGO_PROFILE_DEV_INCREMENTAL=false cargo check --locked --offline
```

For a worktree that runs an app and needs to save disk space, set these options before the first build and keep them in the launch environment for Fast Refresh.

```sh
export CARGO_PROFILE_DEV_DEBUG=0
export CARGO_PROFILE_DEV_INCREMENTAL=false
cargo build --locked --offline
```

Uso `CARGO_PROFILE_DEV_DEBUG=line-tables-only` to keep file and line information for backtraces. On macOS, `CARGO_PROFILE_DEV_SPLIT_DEBUGINFO=packed` puts that information in `.dSYM` bundles and can reduce disk use further. Leave incremental compilation enabled in worktrees where faster repeated builds matter more than disk use. Changing these settings creates a new set of build artifacts. [Cargo profiles](https://doc.rust-lang.org/cargo/reference/profiles.html)

Desktop Storybook uses the same Cargo target directory for its host and its local Fast Refresh worker. The default is `target` in its worktree. When you move that directory, pass `CARGO_TARGET_DIR` in the launch environment. Other desktop apps using `Reloadable::new` can opt in with `Watch::target_dir`. When migrating from an older Desktop Storybook, the previous `target/ffcrate-live/build` can be removed after stopping any older instances that use it.

Start with plain Cargo. If the second worktree still spends a lot of time rebuilding dependencies, measure a compiler cache with the same commit, compiler, profile, target and features in two fresh worktrees. On APFS, Kache and mbx can restore matching files as copy-on-write clones when the cache and targets share a volume. Absolute paths and compiler settings can change artifact bytes even when source code matches. [Kache configuration](https://ninja.kunobi.com/docs/kache/getting-started/configuration) · [sccache](https://github.com/mozilla/sccache#usage) · [mbx output restoration](https://mr-boxington.jdx.dev/installation#supported-platforms)

Let each running Storybook use the source checkout that built it. Give web servers different ports and choose a different simulator or emulator for each native mobile worktree. [Web Storybook development server](/es/guides/web/#live-reload)

## Hosts de escritorio, móvil y web

El ejemplo tiene tres puntos de entrada y una biblioteca de interfaz compartida. La aplicación generada y Storybook también usan la misma biblioteca y se ejecutan por separado.

```text
orders-app/
  Cargo.toml
  Cargo.lock
  README.md
  apps/
    desktop/             # Windows, menus and packaging
    mobile/              # iOS and Android entry points, manifests and permissions
    web/                 # HTTP entry point, SSR, Wasm loading and PWA
  crates/
    orders-ui/
      src/
        lib.rs
        app.rs           # Shared shell and scene composition
        routes.rs        # Route table
        screens/
          orders.rs      # Screen composition and actions
        features/
          order_filter/  # Shared by screens that use the same filter
        shared/
          theme.rs       # Product roles and styling
    orders-domain/       # Order types, validation and rules
    orders-data/         # Data adapters, requests and persistence
  assets/
  docs/
  scripts/
  tests/
```

Declara `OrderSource` en `orders-domain` y proporciona la implementación al arrancar. La interfaz podrá leer pedidos con el mismo contrato en cada entorno. Pon el manifiesto de iOS, Windows Share Target y el service worker en sus respectivos entornos.

```text
desktop / mobile / web ──→ orders-ui   ──┐
                      └──→ orders-data ──┴──→ orders-domain
```

## Dónde poner un cambio {#where-new-code-belongs}

| Cambio | Localización |
| --- | --- |
| Diseño y eventos para una pantalla | Un módulo en `screens/` |
| Validación o reglas de negocio | Tipos de dominio y pruebas de Rust |
| Flujo usado por varias pantallas | Un módulo en `features/` con una API pública pequeña |
| HTTP, SQL, archivos y caché | Un adaptador que convierte los registros de transporte en tipos del dominio |
| Componente o rol de tema compartido entre pantallas | `shared/ui` o `shared/theme` |
| Ajustes del sistema operativo y inicialización del servicio | El paquete de ese entorno |

Agrupa los archivos de un flujo. Reexporta con `pub use` los tipos que necesitan quienes lo usan. Si dos módulos necesitan el mismo tipo, ponlo junto a las reglas o los datos que describe. [Feature-Sliced Design](https://feature-sliced.design/docs/reference/slices-segments) · [Rust visibilidad](https://doc.rust-lang.org/reference/visibility-and-privacy.html)

## Estado y acontecimientos

Construye el árbol `Node` a partir del modelo en `Scene::view`. Cambia el modelo o envía un `WindowCommand` en `Scene::update`. Ejecuta las operaciones de E/S lentas en un servicio o tarea del entorno y transfiere valores propios entre hilos.

Write screens with `ffcrate::view!`. Use the short hook forms in `#[component]` for local state, effects and events. Mount a root function with `ComponentScene`. Inside an existing scene, pair `Scope::render` with `Scope::dispatch`. [Estado y efectos](/es/guides/hooks/)

Guarda el borrador de un campo en su pantalla. Incluye el filtro en la URL si un enlace compartido debe recuperarlo. Persiste ajustes o borradores cuando deban sobrevivir a un reinicio.

Usa el identificador de registro como clave de fila y da una distinta a cada entrada de navegación. Cierra las suscripciones al desmontar el componente que las posee. Separa los modelos de ventana de los ámbitos de `Services` de cada petición. [Arquitectura de escena](/es/guides/architecture/) · [Navegación y vínculos profundos](/es/libraries/routing/)

## Documentación del proyecto

Show JSX first when teaching UI. Use the short hook forms in the first example, and show a named call when the example requires an explicit key. Put Rust models, host setup and build commands next to the step that uses them.

Incluye en `README.md` los comandos de ejecución y prueba, la versión fijada del SDK y los puntos de entrada. Guarda las decisiones de arquitectura en `docs/`.

Describe un resultado reproducible. En `/orders/`, verifica que al volver de los detalles se mantiene el filtro y que al abrir otra lista el filtro empieza vacío.

- En `llms.txt` y en el catálogo de la versión encontrarás Markdown, la API Rust y ejemplos de Storybook para el SDK fijado.
- Usa `ffcrate-testkit` para comprobar la escena compartida. Comprueba el teclado del sistema, los permisos y la firma en el entorno de destino.
- Revisa el grafo de dependencias `normal,build` para las características y el destino que vas a distribuir. Mantén las herramientas de trazas y los datos de prueba en la compilación de desarrollo.

[Desarrollar con el agente local](/es/agents/) · [Migrar de React](/es/guides/migrate-react/)
