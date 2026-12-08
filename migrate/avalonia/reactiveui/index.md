# ReactiveUI → FFCrate

Library · Needs an adapter

8,558 GitHub stars at 2026-12-04. [Source of indicator](https://github.com/reactiveui/ReactiveUI)

## API mapping

| In the original draft | In the FFCrate |
| --- | --- |
| `ReactiveObject, WhenAnyValue` | use_sync_external_store and memo |
| `ReactiveCommand, WhenActivated, Dispose` | Scene action, use_effect and cleanup |

## Port the feature

Compare ReactiveCommand, WhenAnyValue, and activation scopes with state and subscriptions. Separately collect reducers, custom side effects, and error handling.

### Reactive state and selectors

Update the immutable picture of the model according to the desired changes, limit the comparison to the projection of the desired fields.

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

Two changes in a row should give the last picture.

[Example reference](/libraries/hooks/#api)

### Reactive Command and activation

Transfer command availability to computable enabled. Close activation zone subscriptions to cleanup.

`use_effect.rs`

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn editor(cx: &mut Scope<'_>) -> Node {
    let field = use_element_ref();
    use_effect((), move |commands| {
        field.focus(commands);
        None
    });
    view! { <Input reference={field} placeholder="Draft" /> }
}
```

**Check your changes**

Re-activate the screen and check one subscription.

[Example reference](/libraries/hooks/#api)

## Verify the result

Check cancellation commands at care, replay properties, focus and error after delayed emission.

## What FFCrate supports

Rx schedulers and ReactiveUI computation chains are reproduced at the edge of a particular scenario.

[FFCrate documentation](/libraries/hooks/) · [Primary source](https://www.reactiveui.net/docs/)
