# Electron → FFCrate

Rastrea las peticiones del proceso de renderizado a través de preload e IPC antes de portar la primera ventana.

## Correspondencia de API

| En el proyecto original | En la FFCrate |
| --- | --- |
| `BrowserWindow, nativeTheme, BrowserView` | Ventanas, Etapa y WebView |
| `main, renderer, preload, ipcMain.handle` | Acción tipo y el diario WebView |
| React, Vue o DOM en el renderizador | `view!, Node, Scope` |
| `app.getPath, electron-store` | ffcrate-files , Tienda , chequeo de esquema |
| `electron-builder, autoUpdater` | `ffcrate-pack, ffcrate-ota` |

## Porta la función

Mueva una pantalla a los mismos datos de entrada.

### NavegadorWindow y ventana de aplicación

Destacar las ventanas, el estado y el menú. Contenido que depende del cromo, primero déjelo en un WebView aislado.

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

Abra la segunda ventana y compruebe el tema, tamaños y áreas de enfoque.

[Referencia del ejemplo](/es/libraries/desktop/)

### IPC, precarga y comandos

Compare the operation after the host has verified the sender and decoded the payload. Pass a nonnegative integer to each implementation.

```javascript
function openOrder(id) {
  if (id === 0) throw new Error("Invalid order");
  return `Order ${id}`;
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

Invoke the operation with 42 and 0. Check the resulting label and the error.

### Transferencia de componentes del renderizador

Escoja una guía para la interfaz de usuario original, mueva una ruta, ahorre permisos y maneje de proceso principal de trabajo hasta que se sustituya el límite apropiado.

`composition.rs`

```rust
use ffcrate::{Node, view};

fn order_row(title: &str, urgent: bool) -> Node {
    view! {
        <Row class="items-center gap-2">
            <Text text={title}/>
            {if urgent { <Text text="Urgent"/> }}
        </Row>
    }
}
```

**Verifica los cambios**

Compruebe la misma pantalla en macOS / Windows con un teclado y tema.

### Archivos, división de derechos y ajustes

Copia los datos de la aplicación a través de un formato versionado, transfiera los secretos y ajustes del usuario con diferentes adaptadores.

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

Compruebe el lanzamiento sin el archivo de configuración, versión incompatible y migración del usuario.

### Paquete, instalador y autoupdater

Recoger el instalador portátil, comprobar la firma del sistema y la ruta de los datos del usuario.

`pack.rs`

```rust
use ffcrate::{ColorRole, Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let format = use_state(|| 0_usize);
    let change = on_press(|e| format.update(e, |i| (i + 1) % 3));
    let (name, files) = [
        ("Portable", "Application and assets"),
        ("Online", "Installer and mirror URLs"),
        ("Offline", "Installer, index and signed package"),
    ][*format.get()];

    view! {
        <Column gap={8.0}>
            <Text text={name} bold={true}/>
            <Text text={files} wrap={true} color_role={ColorRole::Secondary}/>
            <Button key={change} action={change} label="Next format"/>
        </Column>
    }
}
```

**Verifica los cambios**

Realizar una instalación limpia, luego actualizar desde la versión antigua.

[Referencia del ejemplo](/es/libraries/pack/)

124,287 estrellas GitHub 2026-12-04. [Fuente del indicador](https://github.com/electron/electron)

## Comparación con FFCrate

### Sitio de solicitud

#### `Electron`

Electron separa el principal, precarga y renderizador y suministra el ambiente del cromo.

[Documentación del proyecto](https://www.electronjs.org/docs/latest/tutorial/process-model)

#### FFCrate

La ventana FFCrate nativa dibuja un árbol Rust por medio del host. Los comandos de la lógica y la plataforma del escenario pueden estar conectados directamente o a través de una interfaz de tipo.

[Documentación de FFCrate](/es/libraries/desktop/)

### Entrega de versiones de escritorio

#### `Electron`

Electron utiliza su kit de herramientas de embalaje para artefactos e instaladores.

[Documentación del proyecto](https://www.electron.build/)

#### FFCrate

FFCrate monta variantes portátiles, en línea y sin conexión de un solo proyecto: La pantalla de embalaje e instalación se construyen en su propio SDK .

[Documentación de FFCrate](/es/libraries/pack/)

## Anota el comportamiento original

Inventario principal/preload/renderer, BrowserWindow, IPC, menu, push y derechos de archivo. Asegurar el almacenamiento y el canal de actualización existente.

## Porta la vista

Reemplazar BrowserWindow con una ventana FFCrate nativa, guarda la selección de archivos / eventos del sistema desde el exterior. Mover una ruta. Dejar contenido con el DOM API en WebView aislado.

## Datos y anfitrión

Seleccione un límite de comando estrictamente tipo. Convertir almacenamiento de usuario bajo una copia de su perfil. Firma y migrar auto-actualizar en una versión separada con un rollback.

## Compara las dos versiones

Compruebe la segunda instancia, OS open-file, enlaces, y reiniciar, instalar y guardar su perfil de usuario.

[Documentación del proyecto](https://www.electronjs.org/docs/latest/tutorial/process-model)

## Bibliotecas y herramientas

- [Playwright](/es/migrate/electron/playwright/index.md)
- [electron-builder](/es/migrate/electron/electron-builder/index.md)
- [electron-store](/es/migrate/electron/electron-store/index.md)
- [electron-log](/es/migrate/electron/electron-log/index.md)
- [Actualización de Tauri](/es/migrate/electron/tauri-updater/index.md)
