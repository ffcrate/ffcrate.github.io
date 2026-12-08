# Combine → FFCrate

SDK · Needs an adapter

## API mapping

| In the original draft | In the FFCrate |
| --- | --- |
| `Publisher, sink, AnyCancellable` | exterior imagery |
| `switchToLatest, debounce, receive(on:)` | Operation ID and Host Commands |

## Port the feature

Remove Publisher/Subscriber, Scheduler and AnyCancellable. Convert the desired output to messages or store snapshot, unsubscribe from the owner, save error and backpressure semantics.

### Publisher, sink and cancellation

Support lifecycle subscriptions and error type. When you post frequently, determine which UI images are needed.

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

Remove the screen and make sure no changes come after closing.

[Example reference](/libraries/hooks/#api)

### Operators and flow change

Clearly imagine changing the active source and queuing the delivery line. The UI owner applies only the desired response.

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

After the subscription change, deliver a late result.

## Verify the result

Replay delayed delivery, cancel, and terminate failed publisher, which issues a response after the scene is closed.

## What FFCrate supports

Combine is saved in Swift-bound or rewritten under contract.

[FFCrate documentation](/libraries/worklets/) · [Primary source](https://developer.apple.com/documentation/combine)
