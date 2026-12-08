# ReactiveUI → FFCrate

Biblioteca · Necesita un adaptador

8,558 estrellas GitHub 2026-12-04. [Fuente del indicador](https://github.com/reactiveui/ReactiveUI)

## Correspondencia de API

| En el proyecto original | En la FFCrate |
| --- | --- |
| `ReactiveObject, WhenAnyValue` | use_sync_external_store y memo |
| `ReactiveCommand, WhenActivated, Dispose` | Acción de escena, use_effect y limpieza |

## Porta la función

Compare ReactiveCommand, WhenAnyValue, y los alcances de activación con el estado y las suscripciones. Recopilar separadores, efectos secundarios personalizados y manejo de errores.

### Estado reactiva y selectores

Actualizar la imagen inmutable del modelo según los cambios deseados, limitar la comparación a la proyección de los campos deseados.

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

Dos cambios en una fila deben dar la última imagen.

[Referencia del ejemplo](/es/libraries/hooks/#api)

### Comando Reactivo y activación

Transfiera la disponibilidad de comandos a computable habilitado. Cerrar las suscripciones de zona de activación a la limpieza.

`use_effect.rs`

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn editor(cx: &mut Scope<'_>) -> Node {
    let field = use_element_ref();
    use_effect((), move |commands| {
        field.focus(commands);
        None
    });
    view! { <Input reference={field} placeholder="Draft" /> }
}
```

**Verifica los cambios**

Reactivar la pantalla y comprobar una suscripción.

[Referencia del ejemplo](/es/libraries/hooks/#api)

## Comprueba el resultado

Compruebe los comandos de cancelación en el cuidado, replay propiedades, enfoque y error después de la emisión retardada.

## Qué admite FFCrate

Los cronogramadores Rx y las cadenas de computación ReactiveUI se reproducen al borde de un escenario particular.

[Documentación de FFCrate](/es/libraries/hooks/) · [Fuente primaria](https://www.reactiveui.net/docs/)
