# Kotlin Coroutines / Flow → FFCrate

Biblioteca · Necesita un adaptador

13,822 estrellas GitHub 2026-12-04. [Fuente del indicador](https://github.com/Kotlin/kotlinx.coroutines)

## Correspondencia de API

| En el proyecto original | En la FFCrate |
| --- | --- |
| `StateFlow, SharedFlow, collectAsState` | use_sync_external_store y StoreSignal |
| `flatMapLatest, combine, debounce` | ID de generación, instantáneas, Worklet |

## Porta la función

Disassemble StateFlow/SharedFlow y buffer, donde cancelar y procesar el alcance de la coroutina. Dar al estado a los suscriptores como una instantánea, ejecutar operaciones a largo plazo en el servicio Worklet o host.

### StateFlow and collectAsState

Determinar si el flujo tiene un valor actual o eventos justos. Crear una instantánea inicial y darse de baja cuando se vaya.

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

Compruebe su suscripción antes y después de la primera emisión.

[Referencia del ejemplo](/es/libraries/hooks/#api)

### Transformaciones y cancelaciones

En lugar de cambiar automáticamente la fuente, especifique un ID activo. Utilice datos de propiedad y eventos de resultados individuales para calcular.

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

Descarte el resultado anterior incluso en caso de error de transporte de cancelación.

## Comprueba el resultado

Chequee por conflación, repetición de señales, cancelación en atención y entrega de errores en UI.

## Qué admite FFCrate

La selección del despachador, la retropresión y la cancelación estructural son las responsabilidades del adaptador.

[Documentación de FFCrate](/es/libraries/worklets/) · [Fuente primaria](https://kotlinlang.org/docs/flow.html)
