# Proveedor / CambioNotificador → FFCrate

Biblioteca · Se puede mover

5,248 estrellas GitHub 2026-12-04. [Fuente del indicador](https://github.com/rrousselGit/provider)

## Correspondencia de API

| En el proyecto original | En la FFCrate |
| --- | --- |
| `Provider, MultiProvider, context.read` | Servicios y contexto |
| `ChangeNotifier, notifyListeners, Selector` | `StoreSignal, use_sync_external_store` |

## Porta la función

Seleccione el propietario de los datos y la vida útil de cada proveedor. Servicios de transferencia, datos a través de instantáneas y use_sync_external_store , ponga los valores calculados en selectores limpios.

### Dependencias y herencia

Transfiere dependencias y áreas de sus vidas. Significados cambiantes de árboles, ver a través de Contexto o una imagen externa.

`services.rs`

```rust
use ffcrate::{Node, hooks::Scope, view};
use std::rc::Rc;

struct WorkspaceName(&'static str);

fn workspace(cx: &mut Scope<'_>) -> Node {
    let label = cx
        .use_service::<WorkspaceName>()
        .map_or("Personal", |name| name.0);
    view! { <Text text={label} /> }
}

fn project(cx: &mut Scope<'_>) -> Node {
    cx.provide_services(
        |services| services.insert(Rc::new(WorkspaceName("Design"))),
        |cx| cx.child("workspace", workspace),
    )
}
```

**Verifica los cambios**

Sustituir un proveedor bajo el árbol de masa.

[Referencia del ejemplo](/es/libraries/hooks/#api)

### CambioNotificador y Consumo

Prepare un disparo inmutable antes de notificar y darse de baja del ciclo de vida. El selector transfiera la proyección de los campos deseados.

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

Actualizar el valor fuera del escenario y eliminar el consumidor.

[Referencia del ejemplo](/es/libraries/hooks/#api)

## Comprueba el resultado

Compruebe crear una instancia en el alcance deseado, dos suscripciones independientes, y despejar el oyente después de cerrar.

## Qué admite FFCrate

La semántica de la reeducación heredada Flutter son diferentes: Mantenga el comportamiento deseado y mida las actualizaciones en su lugar.

[Documentación de FFCrate](/es/libraries/hooks/) · [Fuente primaria](https://pub.dev/packages/provider)
