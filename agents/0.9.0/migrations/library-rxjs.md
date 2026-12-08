# RxJS → FFCrate

Library · Needs an adapter

31,727 GitHub stars at 2026-12-04. [Source of indicator](https://github.com/ReactiveX/rxjs)

## API mapping

| In the original draft | In the FFCrate |
| --- | --- |
| `Observable, BehaviorSubject, unsubscribe` | `use_sync_external_store, StoreSignal` |
| `switchMap, combineLatest, debounceTime` | query ID, clean function, timer |

## Port the feature

Transfer the behavior of each pipe as a contract. Specify switchMap as a cancellation of a previous job, concatMap as a queue, shareReplay as a snapshot of a lifetime, deliver events typed.

### Snapshots and clearing subscriptions

Put the adapter between the stream and the snapshot, publish only values that can change the interface, and unsubscribe from lifecycle subscriptions.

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

Sign up after the first event, check the initial value and cancellation.

[Example reference](/libraries/hooks/#api)

### Combination and outdated answers

Move the cancellation and source switching conditions. Input fusion and response filtering should be separate functions.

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

File two requests and one late result.

## Verify the result

Compare the trace when answer race, cancellation, backpressure, and single source error.

## What FFCrate supports

Universal Observable library and RxJS schedulers are not available in FFCrate.

[FFCrate documentation](/libraries/worklets/) · [Primary source](https://rxjs.dev/guide/overview)
