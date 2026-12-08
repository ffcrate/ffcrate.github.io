# Redux Toolkit / RTK Query → FFCrate

Biblioteca · Cobertura parcial

11,249 estrellas GitHub 2026-12-04. [Fuente del indicador](https://github.com/reduxjs/redux-toolkit)

## Correspondencia de API

| En el proyecto original | En la FFCrate |
| --- | --- |
| `createSlice, createReducer, dispatch` | enum Message, net reduce |
| `Provider, useSelector, createApi` | Contexto, use_memo , puerto de datos |

## Porta la función

Representa las acciones y sus datos con enumeraciones Rust, y los reducers con funciones. Conserva los selectores y el orden del middleware. Porta aparte la invalidación por etiquetas y la reversión de RTK Query.

### Slice, Acciones y Reductor

Guardar la semántica de las acciones. Los parches de inmersión son reemplazados por cambiar los campos Rust dentro del reductor o una copia del estado.

`typed_state.rs`

```rust
#[derive(Clone, Debug, Default, PartialEq, Eq)]
struct Orders {
    selected: Option<u64>,
}

enum Message {
    Select(u64),
    Leave,
}

fn reduce(state: &mut Orders, message: Message) {
    state.selected = match message {
        Message::Select(id) => Some(id),
        Message::Leave => None,
    };
}
```

**Verifica los cambios**

Play Select y Leave on the same inputs.

### Proveedor, selectores y RTK Query

La instantánea de origen se convierte en la entrada de selectores. Refetch, etiquetas de caché y middleware RTK Query se desmontan por separado en el adaptador de datos.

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

Presentar la acción y comprobar si los seleccionadores actuales, volver a pedir y cancelar al salir.

[Referencia del ejemplo](/es/libraries/hooks/#api)

## Comprueba el resultado

Reproduce la secuencia grabada de acciones y el resultado de una mutación optimista cuando el servidor falla.

## Qué admite FFCrate

FFCrate ofrece un modelo y suscripciones, middleware Redux y caché de servidor normalizado son implementados por la aplicación.

[Documentación de FFCrate](/es/libraries/hooks/) · [Fuente primaria](https://redux.js.org/toolkit/rtk-query/overview)
