# Swift Observation → FFCrate

APIs and standards can be moved

## API mapping

| In the original draft | In the FFCrate |
| --- | --- |
| `@Observable, @State, withObservationTracking` | State and Scope, computation by photo |
| `Observation callbacks, @Bindable` | `StoreSignal, use_sync_external_store` |

## Port the feature

Collect an immutable snapshot of a state. For Binding, write Action instead of sharing a modifiable link. For observations outside the tree, use_sync_external_store.

### Model, state and reading

Take the variable inputs out of the object you're observing, and the choice of one instance is sufficient as your own state.

`use_state.rs`

```rust
use ffcrate::{Node, component, view};

#[component]
fn counter() -> Node {
    let count = use_state(|| 0_u32);
    let add = on_press(|event| {
        count.update(event, |value| value.saturating_add(1));
    });
    view! { <Button action={add} label={format!("Count {}", count.get())} /> }
}
```

**Check your changes**

Check the change of two independent objects.

[Example reference](/libraries/hooks/#api)

### Relationship to the existing model

While the Swift source is saved, post a typed image after the change, maintain and clear the subscription at the border.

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

Change the model off-screen and make sure to update.

[Example reference](/libraries/hooks/#api)

## Verify the result

Restart the screen after replacing the object, compare the update of individual subscribers and the freshness of the value.

## What FFCrate supports

There is no automatic reading tracking from @Observable in Rust.

[FFCrate documentation](/libraries/hooks/) · [Primary source](https://developer.apple.com/documentation/observation)
