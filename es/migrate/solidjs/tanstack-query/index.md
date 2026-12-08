# TanStack Query → FFCrate

Biblioteca · Cobertura parcial

50,805 estrellas GitHub 2026-12-04. [Fuente del indicador](https://github.com/TanStack/query)

## Correspondencia de API

| En el proyecto original | En la FFCrate |
| --- | --- |
| `queryKey, queryFn, enabled` | clave y ID de solicitud |
| `staleTime, gcTime, initialData` | presupuesto en efectivo y política de frescura |
| `useMutation, onMutate, invalidateQueries` | acción, instantánea de la espalda, refrescación de la dirección |
| `QueryClientProvider, HydrationBoundary` | StoreSignal, suscripción, imagen del servidor |

## Porta la función

Conserva las claves de consulta y las reglas de caducidad. Asigna estados explícitos a las solicitudes pendientes y fallidas. Decide qué mutaciones pueden esperar sin conexión.

### Clave y ejecución de la solicitud

The view consumes one pending, failed or ready result for the active order. Keep query keys, freshness and cancellation in the caller.

```tsx
import type { UseQueryResult } from "@tanstack/react-query";

export function Order({ result }: { result: UseQueryResult<{ title: string }> }) {
  if (result.isPending) return <p>Loading order…</p>;
  if (result.isError) return <p>{result.error.message}</p>;
  return <h1>{result.data.title}</h1>;
}
```

`order_result.rs`

```rust
use ffcrate::{Node, view};

fn order(result: Option<Result<&str, &str>>) -> Node {
    match result {
        None => view! { <Text text="Loading order…"/> },
        Some(Err(message)) => view! { <Text text={message}/> },
        Some(Ok(title)) => view! { <Heading level={1} text={title}/> },
    }
}
```

**Verifica los cambios**

Feed the same pending, failed and ready results to both views and compare their text.

### Efectivo, staleTime y GC

Ajuste TTL y tiempo de almacenamiento por separado. MemoryCache limita la memoria.

`memory_cache.rs`

```rust
#[cfg(feature = "cache")]
use ffcrate::cache::{Limits, MemoryCache};

#[cfg(feature = "cache")]
fn thumbnail(
    cache: &mut MemoryCache<Vec<u8>>,
    key: &str,
    load: impl FnOnce() -> Vec<u8>,
) -> Vec<u8> {
    if let Some(bytes) = cache.get(key) {
        return bytes.clone();
    }
    let bytes = load();
    let _ = cache.insert(key.to_owned(), bytes.clone(), bytes.len() as u64);
    bytes
}

#[cfg(feature = "cache")]
fn thumbnails() -> MemoryCache<Vec<u8>> {
    MemoryCache::new(Limits {
        max_total_bytes: Some(32 * 1024 * 1024),
        ..Limits::default()
    })
}
```

**Verifica los cambios**

Simulate fresh recording, rotting and displacement on the limit.

### Mutaciones y discapacidades

Describir el parche optimista, su respaldo y las teclas afectadas. Use secuencia o idempotencia en el servidor para cambios paralelos.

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

Return 409 durante la actualización optimista y comparar la recuperación de la lista.

### Suscripción y primer cuadro

Conectar la vista a una sola tecla, y el servidor solo llena los datos seguros de antemano. Utilice el evento host para refrescar al regresar.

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

El SSR y el primer resultado del cliente son el mismo, la suscripción se elimina a la salida.

[Referencia del ejemplo](/es/libraries/hooks/#api)

## Comprueba el resultado

Abre dos consumidores de una consulta. Comprueba reutilización, cancelación y nueva suscripción. Corta la conexión durante una mutación y prueba el reintento o la reversión.

## Qué admite FFCrate

FFCrate ofrece caché de recursos y estado de red. La aplicación se ocupa de deduplicar consultas, invalidar, reintentar y revertir cambios optimistas.

[Documentación de FFCrate](/es/api/#ffcrate-cache) · [Fuente primaria](https://tanstack.com/query/latest/docs/framework/react/overview)
