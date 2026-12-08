# SWR → FFCrate

Library · Partial coverage

32,492 GitHub stars at 2026-12-04. [Source of indicator](https://github.com/vercel/swr)

## API mapping

| In the original draft | In the FFCrate |
| --- | --- |
| `useSWR, key, fetcher` | Request ID and selected source |
| `fallbackData, mutate, revalidateOnFocus` | Source image, data port and reactivation |

## Port the feature

Take out the cache key and fetcher, mark revalidation on focus/reconnect and mutate. Give a hook shot with TTL and the current error. Keep the previous value optimistic.

### The key and the belated result

Simulate the switched-off key without a command. Save deduplication and filtering the response by current identifier.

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

**Check your changes**

Switch the key to completion and check the last entry.

### Revalidate, mutate and initialData

Cache, freshness and focus response are separate solutions. Collect the first SSR shot from the same fallbackData.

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

Mutation and subsequent focus do not return the old meaning.

[Example reference](/libraries/hooks/#api)

## Verify the result

Compare calls from two subscribers, tab returns, offline error and optimistic rollback.

## What FFCrate supports

Automatic SWR and mutate cache allocations are not included in the FFCrate.

[FFCrate documentation](/libraries/hooks/) · [Primary source](https://swr.vercel.app/docs/getting-started)
