# Modelo Slint / ModeloRc → FFCrate

API y estándares · Cobertura parcial

## Correspondencia de API

| En el proyecto original | En la FFCrate |
| --- | --- |
| `ModelRc, VecModel, set_row_data` | instantánea |
| `for model, ListView` | FlashList o VirtualRows |

## Porta la función

Reemplazar ModelRc con una instantánea de datos, y row_cambiado con un mensaje al propietario de la escena. Especifique explícitamente el ID de línea y seleccione FlashList o VirtualRows.

### Modelo, actualizaciones y llaves

Notifique a los consumidores cuando cambie el modelo. Mantenga el estado de edición en la clave, no el índice cambiante.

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

Insertar la línea al principio después de editar el tercero.

[Referencia del ejemplo](/es/libraries/hooks/#api)

### Repetidor y virtualización

Describir la altura de la línea y el método de obtención de las líneas visibles. Guardar la elección por separado de la posición.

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

Scroll al medio y cambiar la composición del modelo.

[Referencia del ejemplo](/es/components/virtual-rows/)

## Comprueba el resultado

Revise la inserción/remove de fila en el centro, mueva y edite la cadena visible después de desplazarse.

## Qué admite FFCrate

Los eventos de puntos de Slint ModelTracker y los modelos diferidos son reescritos manualmente.

[Documentación de FFCrate](/es/libraries/layout/) · [Fuente primaria](https://docs.slint.dev/latest/docs/rust/slint/trait.Model)
