# Kotlin Coroutines / Flow → FFCrate

Library · Needs an adapter

13,822 GitHub stars at 2026-12-04. [Source of indicator](https://github.com/Kotlin/kotlinx.coroutines)

## API mapping

| In the original draft | In the FFCrate |
| --- | --- |
| `StateFlow, SharedFlow, collectAsState` | use_sync_external_store and StoreSignal |
| `flatMapLatest, combine, debounce` | Generation ID, snapshot, Worklet |

## Port the feature

Disassemble StateFlow/SharedFlow and buffer, where to cancel and coroutine scope processing. Give the state to subscribers as a snapshot, run long-term operations in Worklet or host service.

### StateFlow and collectAsState

Determine if the stream has a current value or just events. Create an initial snapshot and unsubscribe when you leave.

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

Check your subscription before and after the first emission.

[Example reference](/libraries/hooks/#api)

### Transformations and cancellations

Instead of automatically switching the source, specify an active ID. Use owned data and individual results events to compute.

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

Discard the previous result even in case of a cancellation transport error.

## Verify the result

Check for conflation, signal replay, cancellation on care and error delivery on UI.

## What FFCrate supports

Selection of dispatcher, backpressure and structural cancellation are the adapter’s responsibilities.

[FFCrate documentation](/libraries/worklets/) · [Primary source](https://kotlinlang.org/docs/flow.html)
