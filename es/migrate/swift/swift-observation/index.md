# Observación de giro → FFCrate

APIs y estándares pueden ser movidos

## Correspondencia de API

| En el proyecto original | En la FFCrate |
| --- | --- |
| `@Observable, @State, withObservationTracking` | Estado y alcance, computación por foto |
| `Observation callbacks, @Bindable` | `StoreSignal, use_sync_external_store` |

## Porta la función

Recoge una instantánea inmutable de un estado. Para Binding, escribe Acción en lugar de compartir un enlace modificable. Para las observaciones fuera del árbol, use_sync_external_store.

### Modelo, estado y lectura

Tome las entradas variables fuera del objeto que está observando, y la elección de una instancia es suficiente como su propio estado.

`use_state.rs`

```rust
use ffcrate::{Node, component, view};

#[component]
fn counter() -> Node {
    let count = use_state(|| 0_u32);
    let add = on_press(|event| {
        count.update(event, |value| value.saturating_add(1));
    });
    view! { <Button action={add} label={format!("Count {}", count.get())} /> }
}
```

**Verifica los cambios**

Compruebe el cambio de dos objetos independientes.

[Referencia del ejemplo](/es/libraries/hooks/#api)

### Relación con el modelo existente

Mientras que la fuente Swift se guarda, publique una imagen escrita después del cambio, mantenga y despeje la suscripción en la frontera.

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

Cambia el modelo fuera de pantalla y asegúrate de actualizar.

[Referencia del ejemplo](/es/libraries/hooks/#api)

## Comprueba el resultado

Reinicie la pantalla después de reemplazar el objeto, compare la actualización de los suscriptores individuales y la frescura del valor.

## Qué admite FFCrate

No hay seguimiento automático de lectura de @Observable en Rust .

[Documentación de FFCrate](/es/libraries/hooks/) · [Fuente primaria](https://developer.apple.com/documentation/observation)
