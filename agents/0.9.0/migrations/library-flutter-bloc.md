# Bloc / flutter_bloc → FFCrate

Library · Can be moved

12,496 GitHub stars at 2026-12-04. [Source of indicator](https://github.com/felangel/bloc)

## API mapping

| In the original draft | In the FFCrate |
| --- | --- |
| `Bloc, Cubit, emit` | Scene reducer and message types |
| `BlocBuilder, BlocListener, buildWhen` | Photo by store, Scope, use_effect |

## Port the feature

Leave obvious events and transitions as of now. BlocBuilder is replaced by a subscription to a snapshot, BlocListener is replaced by a clean-up effect, repository is replaced by a typed service.

### Events, states and emit

Comparison states and events, keeping the order of their processing, write commands and network effects from the clean part.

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

Run the same message history and compare the result.

### BlocBuilder, Consumer and Side Effects

The screen reads the picture, the navigation action and the snackbar perform a separate command. Use the required projection to limit the updates.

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

The new image updates the UI without resending the old command.

[Example reference](/libraries/hooks/#api)

## Verify the result

Compare the sequence of states when the two events race and the screen close.

## What FFCrate supports

Priority by event type and debounce must be defined in the appendix.

[FFCrate documentation](/libraries/core/) · [Primary source](https://bloclibrary.dev/)
