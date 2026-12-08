# Pinia → FFCrate

Library · Can be moved

14,776 GitHub stars at 2026-12-04. [Source of indicator](https://github.com/vuejs/pinia)

## API mapping

| In the original draft | In the FFCrate |
| --- | --- |
| `defineStore, state, actions` | Scene state type and action |
| `getters, storeToRefs, $subscribe` | use_memo and use_sync_external_store |

## Port the feature

Move state/actions to Rust, getters leave with clean features, and share pictures through subscriptions. For useStore outside the component, transfer the link to the store explicitly or through Services.

### Status and actions

Save a separate instance of each store and explicit transitions. Patch apply via enum messages or write Rust fields.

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

Repeat the change and reset of the selected order.

### Getters, Subscriptions and SSR

Plug in a snapshot of the source's state. On SSR, create it on request so that user values don't separate.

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

Open two independent SSR sessions and upgrade one store.

[Example reference](/libraries/hooks/#api)

## Verify the result

Check for implicit mutations, single field subscription, scope change, and HMR interaction.

## What FFCrate supports

Plugins Pinia and Vue devtools are not executed.

[FFCrate documentation](/libraries/hooks/) · [Primary source](https://pinia.vuejs.org/introduction.html)
