# FFCrate 0.9.0

## Desarrollar con el agente FFCrate local

El CLI utiliza Python 3.9 o posterior y la biblioteca estándar. El puente de aplicación nativa está disponible en depuración con la función Cargo `agent` habilitada. El servidor MCP utiliza stdio. El puente de aplicación escucha en la boquilla y acepta el token de sesión creado cuando el CLI comienza la aplicación. Un edificio de lanzamiento no tiene puente de agente.

### Iniciar un proyecto con Storybook

```sh
python3 tools/agent/ffcrate-agent new inventory-app
cd inventory-app
cargo run --locked --offline
cargo run --locked --offline --bin storybook
cargo test --locked --offline
```

The generated project builds the app and Storybook as separate executables. Both share the same JSX screens and Rust state. Follow the generated counter for the short hook forms in `#[component]`. Nest children in `view!` and keep fixed styles in literal classes. Pass `--no-storybook` when the app owner has chosen to skip Storybook. An existing project can remove `storybook` desde sus características de Cargo predeterminadas para desactivar la construcción Storybook predeterminada.

### Inicie un objetivo de depuración

```sh
cargo build --locked --offline -p ffcrate-gallery --features agent
python3 tools/agent/ffcrate-agent launch macos

FFCRATE_MOBILE_AGENT=1 sh scripts/build-mobile-storybook.sh ios
python3 tools/agent/ffcrate-agent launch ios --device DEVICE --artifact 'target/mobile/ios/debug/FFCrate Storybook.app'

FFCRATE_MOBILE_AGENT=1 sh scripts/build-mobile-storybook.sh android
python3 tools/agent/ffcrate-agent launch android --device emulator-5554 --artifact target/mobile/android/debug/ffcrate-storybook.apk
```

Uso `launch windows` para un ejecutable construido sobre Windows con la misma característica. En su propia aplicación nativa, llame `Application::agent_from_launcher()` detrás `#[cfg(all(debug_assertions, feature = "agent"))]` y establecer su aplicación `agent` función a `ffcrate/agent`. El lanzamiento móvil acepta `--app-id` y un total cualificado Android `--activity`. Android el lanzamiento necesita un APK depurable así `adb run-as` puede entregar la ficha a la aplicación.

Para la web, utilice `FFCRATE_WEB_PROFILE=web-dev FFCRATE_WEB_AGENT=1 sh scripts/build-web-storybook.sh` . Abra el Storybook localmente servido en un perfil de cromo separado con un puerto DevTools de vuelta, luego ejecutar `launch web --device PORT --artifact URL` . El adaptador utiliza Node.js 22 o posterior. Los objetivos nativos utilizan el árbol semántico FFCrate y el conducto de entrada de host.

### Conectar e inspeccionar

```sh
python3 tools/agent/ffcrate-agent --session SESSION config codex
python3 tools/agent/ffcrate-agent --session SESSION inspect --details
python3 tools/agent/ffcrate-agent --session SESSION test chat-composer
```

Utiliza `config claude` , `config cursor` o `config vscode` para configuración JSON. `tools` imprime los esquemas de entrada para CLI y MCP. `sessions` lista sesiones guardadas. El servidor negocia MCP 2026-07-28 y las revisiones heredadas soportadas del apretón de manos.

Use selectores semánticos con `role`, `name` o una cadena opaca `id`. Los marcos nativos utilizan coordenadas de ventana lógicas. La inspección web incluye elementos debajo del mirador con `presented: false`. Una red de pergaminos de toque al objetivo y comprueba qué elemento recibiría el puntero. La inspección devuelve los controles, el enfoque, el inicio del teclado medido, las identidades de componente, las previsualizaciones de ganchos tipo, los cambios de renderizado, las tasas de llamada de rosca y los lugares de origen. `ffcrate_edit_hook` aplica una edición escrita a través de la DevTools Códec de gancho. `ffcrate_reload` reporta si se aplica un módulo de escena nativa en estadio. El comando web recarga el documento.

El inspector nativo y el inspector web pueden copiar el contexto de un componente seleccionado, incluyendo su fuente, valores de gancho, ruta actual y compromisos recientes. Para la automatización, utilice `ffcrate_element_context` . `ffcrate_preview` abre una historia del catálogo instalado y devuelve una imagen y el árbol renderizado después de que aparezca el encabezado de la historia.

Elija **Inspección** en la barra de herramientas Canvas o **Menú Dev → Abierto DevTools** en la aplicación. Seleccione una vista o componente clave para probar un fondo, color de texto, radio, relleno, espacio, tamaño de fuente o o opacidad. Aplique en la sección de Apariencia y use Apariencia de apariencia para restaurar los valores de la escena. La anulación pertenece a la ventana y ruta de depuración actual, y el inspector lo aplica antes de renderizar el árbol.

### Captura de pruebas repetibles

`ffcrate_test` lee un escenario desde el espacio de trabajo. El ejemplo de compositor de Chat abre la historia, comprueba el enfoque y marcos alrededor del teclado de software real, escribe varias líneas, envía el borrador, y captura captura capturas capturas de pantalla y un archivo de Chrome Trace. El informe registra fallos y artefactos por paso bajo `target/ffcrate-agent/artifacts/`. `counter` es un escenario más corto para componer el proceso inicial selecto

Utilice `ffcrate_evaluate` en múltiples informes de escenarios a fallos de grupo y tiempos de mediana transcurridos por plataforma e historia. Pase `baseline` reporta para comparar las carreras con diferentes instrucciones o herramientas de agente. Mantenga el escenario, objetivo y estado de inicio el mismo a través de las carreras. Utilice `ffcrate_trace_summary` para mediana de fase, p95 y duración máxima, cadencia de llamada, memoria y contadores de visión.

Utilice `ffcrate_accessibility` para encontrar nombres accesibles desaparecidos, identificadores semánticos duplicados y enfoque inválido. Las áreas de impacto pequeñas están marcadas para la revisión manual. Verifique el orden de lectura de pantalla e interacción en el sistema operativo objetivo al aceptar un cambio.

### Autor, construcción y diagnóstico

- `ffcrate_catalog` búsquedas historias, API componentes, bibliotecas y guías. `ffcrate_docs` lee Markdown y `ffcrate_tokens` muestra los valores del tema SDK usos. `scripts/build-docs.sh` y mantener el generado `agents/<version>/` directorio para cada publicación SDK. Uso `--project PATH` para detectar la aplicación SDK o `--version VERSION --docs PATH` para definir un catálogo archivado.
- `ffcrate_scaffold` imprime una pantalla JSX, historia o forma. `ffcrate_map_design` lee documento Figma local y datos variables más asignaciones explícitas. Devuelve una vista JSX e identificaciones que requieren cartografía manual.
- `ffcrate_check` devuelve el diagnóstico del compilador y un registro local. `ffcrate_migrations` extrae deprecaciones de la SDK real. `ffcrate_release_dependencies` comprueba el gráfico normal y de construcción bloqueado.
- `ffcrate_build_artifact` reporta tamaño y SHA-256 para un artefacto de actualización de construcción o firmado. `ffcrate_verify` combina pruebas de paquete, cheques de dependencia, hashes de artefactos y pruebas de escenario. Tanto CLI como MCP reportan fallos en forma legible por máquina.
- `ffcrate_crash_report` acepta informes de Apple `.ips`, lápidas nativas Android y Play Vitals `reportText`, evento Sentry JSON, y FFCrate 's local frame export. Symbolication utiliza el ID de construcción y un archivo de símbolo local verificado. Las operaciones Java/Swift sin direcciones de marco nativas y API de backend de proveedor permanecen fuera de este comando.
- `ffcrate_skills` descubre recetas del espacio de trabajo o lee las entradas `[package.metadata.ffcrate]` `skills` explícitamente declaradas.

### Hook keys in generated code

Use the short forms in examples for readers. When editing app code, preserve any existing explicit key. Use the named `cx` methods in helpers without `#[component]` and where a key is part of the component's contract. Derive keys for repeated calls in one scope from stable item IDs.

| API | When to use an explicit name |
| --- | --- |
| `use_state` | Preserve a state slot when renaming a binding. The window, component instance, key and value schema determine which saved value is read. |
| `use_memo`, `use_ref`, `use_imperative_ref` | Give repeated calls in one scope distinct cache or reference slots. |
| `use_element_ref` | Keep a target key stable when callers address the same element, or assign a distinct key to each target in a loop. |
| `use_effect`, `use_imperative_handle` | Give each effect or handle publication in a reusable helper its own lifecycle slot. Setup and cleanup match by that slot. The short statements have separate slots per call site. |
| `use_sync_external_store` | Choose one slot per subscription when a helper runs several times in one scope. Pass store identity separately to control when to resubscribe. |
| `on`, `on_press` | Preserve an existing action ID or use the same key intentionally for a control's different event kinds. Render and dispatch must calculate the same ID. |
| `use_worklet` | Preserve a lane ID or choose a recognizable thread name for diagnostics. Keep the host program ID as a separate argument. |
| `use_debug_value` | Give diagnostics distinct inspector labels. The label is display text. |

`use_derived`, `use_context`, `use_service`, `use_safe_area`, `use_dimensions`, `use_orientation` y `use_viewport` have no slot-name parameter. `on_worklet` takes the existing worklet handle. See short and named examples in the [hook reference](/es/libraries/hooks/#api).

### Entradas locales de diseño y liberación

Pase la clave del componente Figma o el ID de instancia como la clave en `components`. Un control mapeado necesita un ID de acción. Use `tokens` para mapear un ID variable, nombre o clave para un rol FFCrate. El CLI reporta restricciones que no puede inferir.

```json
{
  "components": {"figma-send-button-key": {"type": "Button", "action": 101, "label": "Send"}},
  "tokens": {"VariableID:31:5": "accent"}
}
```

Archivo de archivos de símbolo junto con la liberación y grabar el per-file SHA-256 utilizando `ffcrate_build_artifact`. El archivo que JSON tiene `schema: 1` y a `builds` objeto clave por identificación de la construcción de un informe de impacto. `path`, `sha256` y `format` (`macho`, `elf`, `pe`). Las entradas de Mach-O también pueden establecerse `arch`. Punto `path` en el archivo DWARF de dSYM, un ELF no activado, o la imagen PE con sus datos de depuración correspondientes. `xcrun atos`. ELF y PE utilizan un instalado `llvm-symbolizer`Las filas sin una construcción que coincida permanecen sin resolver.

```sh
python3 tools/agent/ffcrate-agent call ffcrate_verify --args '{"package":"ffcrate","replays":["target/ffcrate-agent/artifacts/SESSION/runs/RUN/report.json"],"artifacts":["target/release/app"],"output":"ci"}'
```

### Referencias

Next.js proporciona la referencia de la documentación configurada en versión, y Storybook proporciona el catálogo de componentes y referencia de interacción. [Next.js AI tooling](https://nextjs.org/docs/app/guides/ai-agents) , [Storybook MCP](https://storybook.js.org/docs/ai/reference/mcp-server) .

Slint y Flutter muestran cómo separar un backend de prueba rápido de las pruebas de integración de la UI. El escenario FFCrate ejerce la aplicación de ejecución con su teclado del sistema. [Retroceso de pruebas de insignia](https://github.com/slint-ui/slint/blob/master/internal/backends/testing/README.md) , [Flutter WidgetTester](https://api.flutter.dev/flutter/flutter_test/WidgetTester-class.html) , [Dart MCP](https://dart.googlesource.com/ai/+/HEAD/pkgs/dart_mcp_server/README.md) .

Los adaptadores de entrada y choque siguen los contratos de datos publicados. [Tipos de ganglios de Figma](https://developers.figma.com/docs/rest-api/file-node-types/) , [Simbología de Apple](https://developer.apple.com/documentation/xcode/adding-identifiable-symbol-names-to-a-crash-report) , [Archivos de depuración de Sentry](https://docs.sentry.io/platforms/native/data-management/debug-files/) .

Las llamadas Discovery y tool usan los contratos MCP versionados. [MCP discovery](https://modelcontextprotocol.io/specification/2026-07-28/server/discover) , [Versión MCP](https://modelcontextprotocol.io/specification/2026-07-28/basic/versioning) .
