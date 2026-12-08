# Bloc / flutter_bloc → FFCrate

Biblioteca · Se puede mover

12,496 estrellas GitHub 2026-12-04. [Fuente del indicador](https://github.com/felangel/bloc)

## Correspondencia de API

| En el proyecto original | En la FFCrate |
| --- | --- |
| `Bloc, Cubit, emit` | Reductor de escena y tipos de mensajes |
| `BlocBuilder, BlocListener, buildWhen` | Foto por tienda, Alcance, use_effect |

## Porta la función

BlocBuilder es reemplazado por una suscripción a una instantánea, BlocListener es reemplazado por un efecto de limpieza, repositorio es reemplazado por un servicio tipo.

### Eventos, estados y emisiones

Comparación de estados y eventos, manteniendo el orden de su procesamiento, escribe comandos y efectos de red de la parte limpia.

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

Ejecute el mismo historial de mensajes y compare el resultado.

### BlocBuilder, Consumer and Side Effects

La pantalla lee la imagen, la acción de navegación y el snackbar realizan un comando separado. Utilice la proyección requerida para limitar las actualizaciones.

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

La nueva imagen actualiza la interfaz de usuario sin reenviar el antiguo comando.

[Referencia del ejemplo](/es/libraries/hooks/#api)

## Comprueba el resultado

Compare la secuencia de los estados cuando los dos eventos de carrera y la pantalla de cierre.

## Qué admite FFCrate

La prioridad por tipo de evento y el debounce debe definirse en el apéndice.

[Documentación de FFCrate](/es/libraries/core/) · [Fuente primaria](https://bloclibrary.dev/)
