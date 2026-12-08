# GTK → FFCrate

Porta una vista GTK y comprueba acciones, foco de teclado y selección en listas.

## Correspondencia de API

| En el proyecto original | En la FFCrate |
| --- | --- |
| `GtkBuilder, GtkWidget, GSignal` | `View, Rust Node, Action` |
| `GLib MainContext, Idle, GTask` | Worklet and Team Line |
| `GListModel, GtkListItemFactory, SelectionModel` | VirtualRows, clave de registro |
| `AdwApplicationWindow, GtkSettings` | `WindowSpec, ColorRole, host adapter` |

## Porta la función

Mueva una pantalla a los mismos datos de entrada.

### Widgets, propiedades y señales

Pass a title and an urgent flag. Both rows show the title and add Urgent only when the flag is true.

```rust
use gtk4 as gtk;
use gtk::prelude::*;

fn order_row(title: &str, urgent: bool) -> gtk::Box {
    let row = gtk::Box::new(gtk::Orientation::Horizontal, 8);
    row.append(&gtk::Label::new(Some(title)));
    if urgent { row.append(&gtk::Label::new(Some("Urgent"))); }
    row
}
```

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

Toggle the flag and keep the enclosing row identity unchanged.

### MainContexto y Asynchrony

Guardar la vida útil del adaptador nativo en su ciclo, y el puente transmite el resultado a la escena a través de un evento dedicado.

`worklets.rs`

```rust
use ffcrate::{ActionKind, Node, component, hooks::Scope, view};

// Register the worker implementation under this ID in the host.
const PROGRAM: u64 = 39_202;

#[component]
fn calculate(cx: &mut Scope<'_>) -> Node {
    let status = use_state(|| "Idle".to_owned());
    let worker = use_worklet(PROGRAM);
    let run = on_press(|event| {
        status.set(event, "Running".to_owned());
        worker.spawn(event);
        worker.run(event, "48");
    });
    let cancel = on_press(|event| worker.cancel(event));
    cx.on_worklet(&worker, |event| match event.action.kind {
        ActionKind::WorkletProgress
        | ActionKind::WorkletSucceeded
        | ActionKind::WorkletFailed => status.set(event, event.action.value.clone()),
        ActionKind::WorkletCancelled => status.set(event, "Cancelled".to_owned()),
        _ => {}
    });
    view! {
        <View class="gap-2">
            <Text text={status.get()} />
            <Row class="gap-2">
                <Button action={run} label="Calculate" />
                <Button action={cancel} label="Cancel" />
            </Row>
        </View>
    }
}
```

**Verifica los cambios**

Cierre la ventana antes de completar la tarea, compruebe la cancelación.

[Referencia del ejemplo](/es/libraries/hooks/#api)

### ListView, fábricas y selección

Reescribir separadamente la fábrica de líneas y el modelo de selección.

`virtual_rows.rs`

```rust
use ffcrate::{Node, hooks::Scope, view};

fn virtual_rows(_cx: &mut Scope<'_>) -> Node {
    let rows: Vec<_> = (1..=40)
        .map(|i| {
            view! {
                <Row padding={6.0} gap={14.0}>
                    <Text text={format!("Entry {i:02}")}/>
                    <Text text={format!("{} items", 300 + i * 8)}/>
                </Row>
            }
        })
        .collect();
    view! { <VirtualRows key={14} height={161.0} row_height={32.0} overscan={3}>{rows}</VirtualRows> }
}
```

**Verifica los cambios**

Al ordenar, se resalta el mismo registro, y el pergamino permanece dentro de la nueva gama.

[Referencia del ejemplo](/es/components/virtual-rows/)

### Libadwaita, temas y anfitriones

Mueve fichas y tamaños, compruebe el host del sistema de la plataforma de destino. Para las integraciones necesarias de Linux, programe una validación de límite y bucle de eventos.

`theme.rs`

```rust
use ffcrate::{ColorRole, Node, Theme, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let dark = use_state(|| false);
    let toggle = on_press(|e| dark.update(e, |value| !value));
    let theme = if *dark.get() {
        Theme::Dark
    } else {
        Theme::Light
    };

    view! {
        <Column theme={theme} padding={15.0} gap={9.0} radius={10.0}
                background_role={ColorRole::Surface}>
            <Text text="Project ready" color_role={ColorRole::Positive}/>
            <Button key={toggle} action={toggle} label="Switch panel theme"/>
        </Column>
    }
}
```

**Verifica los cambios**

En un host compatible, cambie el tema y repita la prueba del tamaño de la ventana.

[Referencia del ejemplo](/es/libraries/theme/)

1,719 GitHub · estrellas de espejo GTK a 2026-12-04. [Fuente del indicador](https://github.com/GNOME/gtk)

## Comparación con FFCrate

### Acontecimientos de la relación

#### `GTK`

GTK utiliza propiedades de GObject y señales, diseños y ciclos de eventos del sistema.

[Documentación del proyecto](https://docs.gtk.org/gtk4/)

#### FFCrate

FFCrate construye una ventana nativa o DOM de los nodos Rust tipod. Las tareas del sistema pertenecen al host, y el orden de la pantalla se puede reproducir sin el sistema operativo en Testkit.

[Documentación de FFCrate](/es/libraries/core/)

### Componentes de adaptación

#### `GTK`

Libadwaita construye pantallas GTK adaptativas con convenciones visuales especificadas.

[Documentación del proyecto](https://gnome.pages.gitlab.gnome.org/libadwaita/doc/main/)

#### FFCrate

FFCrate combina temas, diseño y capas popup en componentes comunes. Un conjunto de fichas funciona cuando transfiere una pantalla de un escritorio a un host móvil o navegador.

[Documentación de FFCrate](/es/libraries/theme/)

## Anota el comportamiento original

Identificar propiedades, acciones, .ui/.gresource, contexto principal de GLib, y dependencias Wayland/X11/portal.

## Porta la vista

Para el piloto, utilice un FFCrate - host soportado, reescribir contenedores, señales y ListModel. El piloto de la web puede guardar el producto GTK a Linux durante la transferencia.

## Datos y anfitrión

Re-agregar suscripciones pesadas a los eventos del propietario. Guardar el registro del sistema y la configuración de Linux desde el mismo proceso mientras mueve la pantalla.

## Compara las dos versiones

Compare la edición de dos vías, a11y para la lista, el selector de archivos y el trabajo de reiniciar. En Linux, solucione requisitos dependientes de host.

[Documentación del proyecto](https://docs.gtk.org/gtk4/)

## Bibliotecas y herramientas

- [Playwright](/es/migrate/gtk/playwright/index.md)
- [SQLite](/es/migrate/gtk/sqlite/index.md)
- [GStreamer](/es/migrate/gtk/gstreamer/index.md)
- [gtk-rs](/es/migrate/gtk/gtk-rs/index.md)
- [GLib / GObject](/es/migrate/gtk/glib/index.md)
- [libadwaita](/es/migrate/gtk/libadwaita/index.md)
- [Wayland / Linux](/es/migrate/gtk/wayland/index.md)
