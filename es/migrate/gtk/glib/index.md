# GLib / GObject → FFCrate

Biblioteca · Necesita un adaptador

1,778 GitHub · estrellas de espejo GLib a 2026-12-04. [Fuente del indicador](https://github.com/GNOME/glib)

## Correspondencia de API

| En el proyecto original | En la FFCrate |
| --- | --- |
| `GObject properties, signal, notify` | Imagen escrita y StoreSignal |
| `MainContext, idle_add, GTask` | equipo y folleto de trabajo |

## Porta la función

Transfiera su señal, MainContext y los temporizadores GSource al ciclo de vida del propietario. Captura su fortuna. Describe los flujos de propiedad y desconecta las señales con FFI.

### Propiedades, notificación y modelo

Datos separados GObject de propiedad GLib. Adaptador nativo transmite la imagen cuando desea notificar, limpiar rompe la conexión.

`use_sync_external_store.rs`

```rust
use ffcrate::{
    Node, component,
    hooks::{Scope, StoreSignal},
    view,
};
use std::cell::{Cell, RefCell};

thread_local! {
    static REVISION: Cell<u32> = const { Cell::new(0) };
    static LISTENER: RefCell<Option<StoreSignal>> = const { RefCell::new(None) };
}

// A single subscription for this example. Use a listener map for multiple mounts.
#[component]
fn status(cx: &mut Scope<'_>) -> Node {
    let revision = use_sync_external_store(
        (),
        |signal| {
            LISTENER.with_borrow_mut(|listener| *listener = Some(signal));
            Box::new(|| LISTENER.with_borrow_mut(|listener| *listener = None))
        },
        || REVISION.get(),
        || 0,
    );
    let refresh = on_press(|_| {
        REVISION.set(REVISION.get().saturating_add(1));
        LISTENER.with_borrow(|listener| {
            if let Some(signal) = listener {
                signal.notify();
            }
        });
    });
    view! { <Button action={refresh} label={format!("Revision {revision}")} /> }
}
```

**Verifica los cambios**

Compruebe la lectura inicial y la eliminación del oyente.

[Referencia del ejemplo](/es/libraries/hooks/#api)

### Tareas básicas de ciclo y antecedentes

Guardar el ciclo GLib al antiguo anfitrión si sigue sirviendo la superficie. Transferir tareas a gran escala con un ID revocado.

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

Complete la ventana durante la tarea y compruebe la limpieza.

[Referencia del ejemplo](/es/libraries/hooks/#api)

## Comprueba el resultado

Comprueba la cancelación de GTask, la eliminación del temporizador y sin llamada después de la apagada.

## Qué admite FFCrate

El ciclo principal de GLib permanece en el host GTK. FFCrate se basa en sus propios ciclos de sistema operativo.

[Documentación de FFCrate](/es/libraries/worklets/) · [Fuente primaria](https://docs.gtk.org/glib/)
