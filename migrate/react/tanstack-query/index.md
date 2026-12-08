# TanStack Query → FFCrate

Library · Partial coverage

50,805 GitHub stars at 2026-12-04. [Source of indicator](https://github.com/TanStack/query)

## API mapping

| In the original draft | In the FFCrate |
| --- | --- |
| `queryKey, queryFn, enabled` | typed key and request ID |
| `staleTime, gcTime, initialData` | budget cash and freshness policy |
| `useMutation, onMutate, invalidateQueries` | action, rollback snapshot, address refresh |
| `QueryClientProvider, HydrationBoundary` | StoreSignal, subscription, server image |

## Port the feature

Keep the query keys and the rules for when data becomes stale. Give pending and failed requests explicit states, and decide which mutations may wait while offline.

### Key and execution of the request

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

**Check your changes**

Feed the same pending, failed and ready results to both views and compare their text.

### Cash, staleTime and GC

Set TTL and storage time separately. MemoryCache limits memory. Timestamps, background update and deduplication implement around it.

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

**Check your changes**

Simulate fresh recording, rotting and displacement on the limit.

### Mutations and disabilities

Describe the optimistic patch, its backup, and the keys affected. Use sequence or idempotency on the server for parallel changes.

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

**Check your changes**

Return 409 during the optimistic update and compare the list recovery.

### Subscription and first picture

Connect the view to a single keyshot, and the server only fills in secure data in advance. Use the host event to refresh when returning.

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

**Check your changes**

The SSR and the first customer result are the same, the subscription is deleted upon departure.

[Example reference](/libraries/hooks/#api)

## Verify the result

Open two consumers of one query. Check request reuse, cancellation and resubscription. Go offline during a mutation and check retry or rollback.

## What FFCrate supports

FFCrate supplies a resource cache and network state. The app supplies query deduplication, invalidation, retries and optimistic mutation rollback.

[FFCrate documentation](/api/#ffcrate-cache) · [Primary source](https://tanstack.com/query/latest/docs/framework/react/overview)
