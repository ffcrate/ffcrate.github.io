# Tauri → FFCrate

Decide qué contenido conservar en WebView y relaciona los comandos que llegan al entorno Rust.

## Correspondencia de API

| En el proyecto original | En la FFCrate |
| --- | --- |
| `Tauri WebView, React/Vue frontend` | Escena y ventana, ffcrate-webview |
| `invoke, #[tauri::command], managed State` | Acción, Servicios, Mensajes verificados |
| `Tauri plugin, permissions` | Paquetes y Solicitud/Reply |
| `Tauri Store, appDataDir` | Tienda, ffcrate-files , importaciones versionadas |
| `tauri build, updater, plugin store` | ffcrate-pack firmada por el índice OTA |

## Porta la función

Mueva una pantalla a los mismos datos de entrada.

### WebView, Window y UI

Seleccione scripts que se pueden expresar como nodos compartidos. Para superficies HTML con importantes APIs del navegador, seleccione WebView.

`desktop.rs`

```rust
use ffcrate::{GlobalId, Node, WindowSpec, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let presented = use_state(|| false);
    let toggle = on_press(|e| presented.update(e, |value| !value));
    let spec = WindowSpec::new("Project inspector", "inspector", 520, 370).custom_chrome(true);

    let window = if *presented.get() {
        view! {
            <Dialog id={GlobalId::new(36)} title={spec.title} on_dismiss={toggle}>
                <Text text={format!("{} × {} · /{}", spec.width, spec.height, spec.route)}/>
            </Dialog>
        }
    } else {
        view! { <Spacer/> }
    };
    view! {
        <Column gap={9.0}>
            <Text text="Secondary window route: inspector" wrap={true}/>
            <Button key={toggle} action={toggle} label="Show window"/>
            {window}
        </Column>
    }
}
```

**Verifica los cambios**

Echa un vistazo a las ventanas regulares, la disponibilidad y la página integrada separada.

[Referencia del ejemplo](/es/libraries/desktop/)

### Equipos, estado y capacidades

Compare the Rust operation registered with the host. Both return an order label for a positive ID and an error for zero.

```rust
#[tauri::command]
fn open_order(id: u64) -> Result<String, String> {
    if id == 0 { return Err("Invalid order".into()); }
    Ok(format!("Order {id}"))
}
```

`validated_order.rs`

```rust
fn open_order(id: u64) -> Result<String, &'static str> {
    (id > 0)
        .then(|| format!("Order {id}"))
        .ok_or("Invalid order")
}
```

**Verifica los cambios**

Supply 42 and 0 to both operations. Check the returned text and the validation error.

### Plugins y consultas nativas

Marque la operación, los anfitriones soportados y los permisos requeridos. Seleccione un reemplazo de script, incluyendo la cancelación de diálogo.

`system_capability.rs`

```rust
use ffcrate::system::{Operation, Reply, Request, Status};

fn capabilities(action_id: u64) -> Request {
    Request::capabilities(action_id)
}

fn result(encoded: &str, operation: Operation) -> Result<bool, String> {
    let reply = Reply::decode(encoded).ok_or("Invalid host reply")?;
    if reply.status != Status::Ready {
        return Err(reply
            .message()
            .unwrap_or("Operation unavailable")
            .to_owned());
    }
    Ok(reply.supports(operation))
}
```

**Verifica los cambios**

Comprobar la capacidad no disponible y regresa después de la acción del sistema.

### Almacenar, configurar y datos de usuario

Eliminar la exportación de llaves, dejar los valores deseados en el almacenamiento antiguo antes de comprobar. Versión el nuevo formato.

`versioned_import.rs`

```rust
use std::collections::BTreeMap;

#[derive(Default, Debug, PartialEq, Eq)]
struct Preferences {
    compact: bool,
    limit: u32,
}

fn read_export(fields: &BTreeMap<String, String>) -> Result<Preferences, &'static str> {
    if fields.get("version").map(String::as_str) != Some("1") {
        return Err("unsupported export version");
    }
    Ok(Preferences {
        compact: fields
            .get("compact")
            .ok_or("missing compact")?
            .parse()
            .map_err(|_| "invalid compact flag")?,
        limit: fields
            .get("limit")
            .ok_or("missing limit")?
            .parse()
            .map_err(|_| "invalid page limit")?,
    })
}
```

**Verifica los cambios**

Compruebe la versión desconocida, reimportar y valorar con Unicode.

### Empaquetado y firma de actualizaciones

Separar el ID de aplicación, las claves de firma y la liberación regular, y guardar un camino de recuperación regular para el artefacto dañado.

`ota.rs`

```rust
use ffcrate::{ColorRole, Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let checked = use_state(|| false);
    let check = on_press(|e| checked.update(e, |value| !value));
    let mirrors = [
        ("Primary", None),
        ("Mirror 1", Some([1, 3, 0])),
        ("Mirror 2", Some([1, 10, 0])),
    ];
    let installed = [1, 2, 0];
    let result = mirrors
        .iter()
        .filter_map(|(name, version)| version.filter(|v| *v > installed).map(|v| (name, v)))
        .max_by_key(|(_, version)| *version);
    let status = match result {
        Some((mirror, [major, minor, patch])) if *checked.get() => {
            format!("{major}.{minor}.{patch} · {mirror}")
        }
        _ => String::from("Installed 1.2.0"),
    };

    view! {
        <Column gap={8.0}>
            <Text text={status} color_role={ColorRole::Positive}/>
            <Text wrap={true} text="Primary source unavailable · two mirrors"/>
            <Button key={check} action={check} label="Compare versions"/>
        </Column>
    }
}
```

**Verifica los cambios**

Compruebe dos espejos, la firma incorrecta y la devolución de rollo.

[Referencia del ejemplo](/es/libraries/ota/)

113,498 estrellas GitHub al 2026-12-04. [Fuente del indicador](https://github.com/tauri-apps/tauri)

## Comparación con FFCrate

### Ventana y límite UI

#### `Tauri`

Tauri conecta la interfaz web en el sistema WebView con comandos Rust.

[Documentación del proyecto](https://v2.tauri.app/concept/architecture/)

#### FFCrate

Describir la interfaz FFCrate y el modelo de dominio con tipos Rust comunes para Canvas nativos. El WebView incorporado está disponible para pantallas web aisladas.

[Documentación de FFCrate](/es/libraries/desktop/)

### Actualización del anexo

#### `Tauri`

Tauri updater verifica la firma del artefacto y utiliza paquetes de plataforma.

[Documentación del proyecto](https://v2.tauri.app/plugin/updater/)

#### FFCrate

FFCrate comprueba el índice y el paquete firmados, puede elegir la versión más reciente de varios espejos. Los lanzamientos de GitHub o páginas son adecuados como una distribución de archivos.

[Documentación de FFCrate](/es/libraries/ota/)

## Anota el comportamiento original

Lista invoca, capacidades, ventanas, comandos plugin, protocolo de archivo e IPC. Define lo que necesitas de Linux, escritorio y host móvil.

## Porta la vista

Seleccione la ventana o la ruta web nativa FFCrate. Inserte la porción HTML-dependiente como WebView con RPC explícito. Transfiera las ventanas restantes a Application y WindowCommand.

## Datos y anfitrión

Reutilizar los comandos Rust a través de los servicios y reducir el borde IPC. Limite los derechos en el nivel API, guarde las carpetas de usuario, formatos y la firma del paquete.

## Compara las dos versiones

Para cada ventana, verifique arrastrar/drop, cerrar, enlaces profundos, RPC versión desajusttch y WebView modelo de seguridad.

[Documentación del proyecto](https://v2.tauri.app/concept/architecture/)

## Bibliotecas y herramientas

- [comandos de Tauri / WebView](/es/migrate/tauri/tauri/index.md)
- [Playwright](/es/migrate/tauri/playwright/index.md)
- [Diálogo de Tauri](/es/migrate/tauri/tauri-dialog/index.md)
- [Actualización de Tauri](/es/migrate/tauri/tauri-updater/index.md)
- [Tauri Shell / sidecars](/es/migrate/tauri/tauri-plugin-shell/index.md)
- [Tauri Store](/es/migrate/tauri/tauri-store/index.md)
