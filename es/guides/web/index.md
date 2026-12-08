# Exportación web y estática

Renderiza HTML en el servidor o durante la compilación. Añade una sesión de navegador si la página debe responder al usuario.

## Elige HTML, DOM o Canvas {#rendering}

| Objetivo | API o host | Qué obtiene el lector |
| --- | --- | --- |
| HTML de servidor o exportación estática | `Dom::new` y `Dom::html` | HTML con la primera vista ya renderizada |
| Aplicación web interactiva | `Session`, Wasm y el adaptador de navegador | Actualizaciones del DOM, entrada y navegación del navegador |
| Previsualización de dispositivo y componente | `ffcrate-preview` y su adaptador Canvas | Escena interactiva en el área visible y segura elegida |

La exportación de Night Signal escribe la vista inicial y las portadas en disco. El Storybook web también conecta una sesión Wasm y en modo SPA puede arrancar con un nodo raíz vacío. [Exporta la primera pantalla a HTML](/es/guides/ship/web-host/)

## Ejecute el Web Storybook {#storybook}

Ejecuta estos comandos desde el repositorio del SDK en una shell POSIX. Compilan y sirven la exportación de publicación predeterminada. [Destino WebAssembly de Rust](https://doc.rust-lang.org/rustc/platform-support/wasm32-unknown-unknown.html)

```sh
rustup target add wasm32-unknown-unknown
./scripts/build-web-storybook.sh
./target/release/ffcrate-web-storybook serve target/storybook-web 127.0.0.1:4387
```

Abre la historia Navigation, escribe un borrador, entra en el detalle y pulsa Atrás en el navegador. El borrador debería seguir ahí. Abre la entrada SPA para ver la misma aplicación arrancar desde el cliente. Si usas otro perfil de compilación, sustituye las rutas del ejecutable y de salida. [Ejemplo Navigation](http://127.0.0.1:4387/navigation/) · [Entrada SPA](http://127.0.0.1:4387/?render=spa) · [Módulo web](/es/libraries/web/)

## Rebuild and reload during development {#live-reload}

From the SDK root, start the debug development server.

```sh
cargo run --locked --offline -p ffcrate-web-storybook -- dev 127.0.0.1:0
```

Open the address printed by the server. Port `0` picks a free port, so another worktree can run the same command concurrently. To open Storybook from another device on your network, supply the development machine's LAN address and a port, and open the printed URL on that device.

If your Rust toolchain has no bundled WebAssembly linker, set `CARGO_TARGET_WASM32_UNKNOWN_UNKNOWN_LINKER` to the absolute path of an installed `wasm-ld` before starting the server.

The server watches scene, SDK and asset sources and publishes a complete build after a successful export. The browser reloads its current URL, which starts a new Wasm session. If a build fails, the page keeps the last successful export and shows a notice while the compiler errors stay in the terminal. The development page skips service-worker registration. Use the release export to exercise offline installation.

## Mantener el primer render consistente {#hydration}

Para SSR, genera el HTML inicial con la misma ruta, tema, datos y claves de nodo que leerá el navegador al hidratar. Ejecuta los efectos exclusivos del navegador después del montaje. Usa un estado por petición y deja las respuestas con datos privados fuera de la caché pública del service worker.

## Comprobar un despliegue sin conexión {#offline}

Sirve la aplicación por HTTPS en la ruta base configurada. Usa `application/wasm` para los archivos Wasm. Carga una página, espera a que el service worker la controle, desconecta la red y recarga una ruta pública. Vuelve a conectarte, sirve otra compilación y comprueba que carga los archivos nuevos. Un worker solo controla las URL de su ámbito, así que repite la prueba en la ruta de despliegue. [Ámbito del service worker](https://web.dev/learn/pwa/service-workers#scope)

## Muévete a un anfitrión nativo {#mobile}

Usa el Storybook nativo para comprobar permisos, teclado en pantalla y acciones del lector de pantalla. La vista de teléfono sirve para el diseño y las áreas seguras. El dispositivo o simulador ejecuta la integración con la plataforma. [Lección sobre el entorno móvil](/es/guides/ship/mobile-host/)
