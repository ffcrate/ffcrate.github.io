# RxJS → FFCrate

Biblioteca · Necesita un adaptador

31,727 estrellas GitHub 2026-12-04. [Fuente del indicador](https://github.com/ReactiveX/rxjs)

## Correspondencia de API

| En el proyecto original | En la FFCrate |
| --- | --- |
| `Observable, BehaviorSubject, unsubscribe` | `use_sync_external_store, StoreSignal` |
| `switchMap, combineLatest, debounceTime` | ID de consulta, función limpia, temporizador |

## Porta la función

Transfiera el comportamiento de cada tubo como contrato. Especifique el switchMap como cancelación de un trabajo anterior, concatMap como una cola, shareReplay como una instantánea de una vida, entrega eventos tipo.

### Corridas y suscripciones de compensación

Ponga el adaptador entre el flujo y la instantánea, publique sólo valores que pueden cambiar la interfaz, y descríbete de las suscripciones del ciclo de vida.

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

Regístrese después del primer evento, verifique el valor inicial y la cancelación.

[Referencia del ejemplo](/es/libraries/hooks/#api)

### Respuestas combinadas y obsoletas

Mover las condiciones de cancelación y de conmutación de fuente. La fusión de entrada y el filtrado de respuesta deben ser funciones separadas.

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

Archivo de dos peticiones y un resultado tardío.

## Comprueba el resultado

Compare el rastro cuando la respuesta raza, cancelación, retropresión y error de una sola fuente.

## Qué admite FFCrate

Biblioteca Universal Observable y los cronogramas RxJS no están disponibles en FFCrate.

[Documentación de FFCrate](/es/libraries/worklets/) · [Fuente primaria](https://rxjs.dev/guide/overview)
