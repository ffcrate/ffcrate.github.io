# Slint Model / ModelRc → FFCrate

APIs and standards · Partial coverage

## API mapping

| In the original draft | In the FFCrate |
| --- | --- |
| `ModelRc, VecModel, set_row_data` | snapshot |
| `for model, ListView` | FlashList or VirtualRows |

## Port the feature

Replace ModelRc with a snapshot of data, and row_changed with a message to the owner of the scene. Explicitly specify the line ID and select FlashList or VirtualRows.

### Model, updates and keys

Notify consumers when you change the model. Keep the edit state on the key, not the changeable index.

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

Insert the line at the beginning after editing the third.

[Example reference](/libraries/hooks/#api)

### Repeater and virtualization

Describe the height of the line and the method of obtaining the visible lines. Store the choice separately from the position.

`virtual_rows.rs`

```rust
use ffcrate::{Node, hooks::Scope, view};

fn virtual_rows(_cx: &mut Scope<'_>) -> Node {
    let rows: Vec<_> = (1..=40)
        .map(|i| {
            view! {
                <Row padding={6.0} gap={14.0}>
                    <Text text={format!("Entry {i:02}")}/>
                    <Text text={format!("{} items", 300 + i * 8)}/>
                </Row>
            }
        })
        .collect();
    view! { <VirtualRows key={14} height={161.0} row_height={32.0} overscan={3}>{rows}</VirtualRows> }
}
```

**Check your changes**

Scroll to the middle and change the composition of the model.

[Example reference](/components/virtual-rows/)

## Verify the result

Check the row insert/remove in the middle, move and edit the visible string after scrolling.

## What FFCrate supports

Slint ModelTracker point events and deferred models are manually rewritten.

[FFCrate documentation](/libraries/layout/) · [Primary source](https://docs.slint.dev/latest/docs/rust/slint/trait.Model)
