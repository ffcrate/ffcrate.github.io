# Pinia → FFCrate

Biblioteca · Se puede mover

14,776 estrellas GitHub 2026-12-04. [Fuente del indicador](https://github.com/vuejs/pinia)

## Correspondencia de API

| En el proyecto original | En la FFCrate |
| --- | --- |
| `defineStore, state, actions` | Tipo de estado de escena y acción |
| `getters, storeToRefs, $subscribe` | use_memo y use_sync_external_store |

## Porta la función

Mover estado/acciones a Rust , getters salir con características limpias, y compartir imágenes a través de suscripciones. Para usoStore fuera del componente, transferir el enlace a la tienda explícitamente o a través de Servicios.

### Situación y medidas

Guardar una instancia separada de cada tienda y transiciones explícitas. Patch aplicar a través de mensajes enum o escribir campos Rust.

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

Repita el cambio y el reinicio del pedido seleccionado.

### Getters, suscripciones y SSR

Enchufe una instantánea del estado de la fuente. En SSR, crearlo a petición para que los valores del usuario no se separen.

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

Abrir dos sesiones independientes de SSR y actualizar una tienda.

[Referencia del ejemplo](/es/libraries/hooks/#api)

## Comprueba el resultado

Comprobar las mutaciones implícitas, la suscripción a un solo campo, el cambio de alcance y la interacción HMR.

## Qué admite FFCrate

Plugins Pinia y Vue devtools no se ejecutan.

[Documentación de FFCrate](/es/libraries/hooks/) · [Fuente primaria](https://pinia.vuejs.org/introduction.html)
