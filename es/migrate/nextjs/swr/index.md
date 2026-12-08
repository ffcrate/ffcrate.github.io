# SWR → FFCrate

Biblioteca · Cobertura parcial

32,492 estrellas GitHub al 2026-12-04. [Fuente del indicador](https://github.com/vercel/swr)

## Correspondencia de API

| En el proyecto original | En la FFCrate |
| --- | --- |
| `useSWR, key, fetcher` | Solicitud de identificación y fuente seleccionada |
| `fallbackData, mutate, revalidateOnFocus` | Imagen fuente, puerto de datos y reactivación |

## Porta la función

Saque la llave de caché y fetcher, marque la revalidación en enfoque/reconecte y mutar. Dar un tiro de gancho con TTL y el error actual. Mantenga el valor anterior optimista.

### La clave y el resultado aplazado

Simula la tecla de conmutación sin un comando. Guardar la deduplicación y filtrar la respuesta por el identificador actual.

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

Cambiar la llave para completar y comprobar la última entrada.

### Revalidate, mutate and initialData

Cache, frescura y respuesta de enfoque son soluciones separadas. Recoger el primer disparo SSR desde el mismo retrocesoData.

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

La mutación y el enfoque posterior no devuelven el viejo significado.

[Referencia del ejemplo](/es/libraries/hooks/#api)

## Comprueba el resultado

Compare las llamadas de dos suscriptores, las devoluciones de la pestaña, el error sin conexión y la devolución optimista.

## Qué admite FFCrate

Las asignaciones automáticas de SWR y caché mutado no están incluidas en el FFCrate.

[Documentación de FFCrate](/es/libraries/hooks/) · [Fuente primaria](https://swr.vercel.app/docs/getting-started)
