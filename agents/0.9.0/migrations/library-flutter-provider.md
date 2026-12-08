# Provider / ChangeNotifier → FFCrate

Library · Can be moved

5,248 GitHub stars at 2026-12-04. [Source of indicator](https://github.com/rrousselGit/provider)

## API mapping

| In the original draft | In the FFCrate |
| --- | --- |
| `Provider, MultiProvider, context.read` | Services and Context |
| `ChangeNotifier, notifyListeners, Selector` | `StoreSignal, use_sync_external_store` |

## Port the feature

Select the owner of the data and the lifetime of each provider. Transfer services by Services, data through snapshots and use_sync_external_store, put the calculated values in clean selectors.

### Dependencies and inheritance

Transfer dependencies and areas of their lives. Tree-changing meanings, see through Context or an external image.

`services.rs`

```rust
use ffcrate::{Node, hooks::Scope, view};
use std::rc::Rc;

struct WorkspaceName(&'static str);

fn workspace(cx: &mut Scope<'_>) -> Node {
    let label = cx
        .use_service::<WorkspaceName>()
        .map_or("Personal", |name| name.0);
    view! { <Text text={label} /> }
}

fn project(cx: &mut Scope<'_>) -> Node {
    cx.provide_services(
        |services| services.insert(Rc::new(WorkspaceName("Design"))),
        |cx| cx.child("workspace", workspace),
    )
}
```

**Check your changes**

Substitute one provider under the dough tree.

[Example reference](/libraries/hooks/#api)

### ChangeNotifier and Consumer

Prepare an immutable shot before notify and unsubscribe from lifecycle. Selector transfer the projection of the desired fields.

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

Update the value off-stage and remove the consumer.

[Example reference](/libraries/hooks/#api)

## Verify the result

Check to create one instance on the desired scope, two independent subscriptions, and clear the listener after closing.

## What FFCrate supports

The semantics of inherited rebuild Flutter are different: Keep the desired behavior and measure updates in place.

[FFCrate documentation](/libraries/hooks/) · [Primary source](https://pub.dev/packages/provider)
