# Redux Toolkit / RTK Query → FFCrate

Library · Partial coverage

11,249 GitHub stars at 2026-12-04. [Source of indicator](https://github.com/reduxjs/redux-toolkit)

## API mapping

| In the original draft | In the FFCrate |
| --- | --- |
| `createSlice, createReducer, dispatch` | enum Message, net reduce |
| `Provider, useSelector, createApi` | Context, use_memo, data port |

## Port the feature

Represent actions and their payloads with Rust enums and reducers with functions. Keep selectors and middleware order. Port RTK Query tag invalidation and mutation rollback separately.

### Slice, Actions and Reducer

Save the semantics of actions. Immer patches are replaced by changing the Rust fields inside the reducer or a copy of the state.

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

Play Select and Leave on the same inputs.

### Provider, selectors and RTK Query

The source snapshot becomes the input of selectors. Refetch, cache tags and middleware RTK Query disassemble separately in the data adapter.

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

Submit the action and check for current selectors, re-query and cancellation when leaving.

[Example reference](/libraries/hooks/#api)

## Verify the result

Reproduce the recorded sequence of actions and the result of an optimistic mutation when the server fails.

## What FFCrate supports

FFCrate gives a model and subscriptions, middleware Redux and normalized server cache are implemented by the application.

[FFCrate documentation](/libraries/hooks/) · [Primary source](https://redux.js.org/toolkit/rtk-query/overview)
