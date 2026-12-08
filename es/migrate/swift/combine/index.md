# Combine → FFCrate

SDK · Necesita un adaptador

## Correspondencia de API

| En el proyecto original | En la FFCrate |
| --- | --- |
| `Publisher, sink, AnyCancellable` | imagen exterior |
| `switchToLatest, debounce, receive(on:)` | Operación ID y comandos anfitriones |

## Porta la función

Eliminar Editor/Subscriptor, Programador y CualquierCancelar. Convertir la salida deseada en mensajes o almacenar instantáneas, darse de baja del propietario, guardar error y semántica de la presión.

### Editor, fregadero y cancelación

Soporta suscripciones de ciclo de vida y tipo de error. Cuando publiques con frecuencia, determinar qué imágenes de interfaz de usuario son necesarias.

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

Quitar la pantalla y asegurarse de que no se produzcan cambios después del cierre.

[Referencia del ejemplo](/es/libraries/hooks/#api)

### Operadores y cambio de flujo

Imagínese claramente cambiar la fuente activa y hacer cola en la línea de entrega. El propietario de la interfaz de usuario aplica sólo la respuesta deseada.

`query_result.rs`

```rust
#[derive(Default)]
struct Query<T> {
    active: u64,
    result: Option<Result<T, String>>,
}

impl<T> Query<T> {
    fn start(&mut self) -> u64 {
        self.active += 1;
        self.active
    }

    fn finish(&mut self, ticket: u64, result: Result<T, String>) -> bool {
        if self.active != ticket {
            return false;
        }
        self.result = Some(result);
        true
    }
}
```

**Verifica los cambios**

Después del cambio de suscripción, entrega un resultado tardío.

## Comprueba el resultado

Replay retraso en la entrega, cancelar y terminar editor fallido, lo que emite una respuesta después de que la escena esté cerrada.

## Qué admite FFCrate

La combinación se guarda en Swift-bound o reescrita bajo contrato.

[Documentación de FFCrate](/es/libraries/worklets/) · [Fuente primaria](https://developer.apple.com/documentation/combine)
