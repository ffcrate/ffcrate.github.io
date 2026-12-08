# gtk-rs → FFCrate

Library · Needs an adapter

2,360 GitHub stars at 2026-12-04. [Source of indicator](https://github.com/gtk-rs/gtk4-rs)

## API mapping

| In the original draft | In the FFCrate |
| --- | --- |
| `gtk4::Widget, gio::ListModel, composite template` | Node, View and stage |
| `glib::clone!, connect_*, MainContext` | use_effect, StoreSignal and host |

## Port the feature

Save the Rust data model and highlight the GTK binding. Transfer one screen with layout, gestures and subscriptions to Scene, and transmit the GTK system actions through the interface.

### Objects GTK and Rust-views

The core of the domain can be reused in Rust. Separate gtk4 objects from Rust structures and build a new UI from data.

`composition.rs`

```rust
use ffcrate::{Node, view};

fn order_row(title: &str, urgent: bool) -> Node {
    view! {
        <Row class="items-center gap-2">
            <Text text={title}/>
            {if urgent { <Text text="Urgent"/> }}
        </Row>
    }
}
```

**Check your changes**

A single fixture gives the same keys and line text.

### Rc, glib::clone and subscriptions

Do not transfer the GTK pointers to the tree. Use snapshot and the signal at the border of the Rust host, remove connect when closed.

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

Change the original model after closing and check for no call.

[Example reference](/libraries/hooks/#api)

## Verify the result

Check focus order, Drag and Drop, close the dialog, and update the data after the return.

## What FFCrate supports

For native Linux, use an existing pilot host. The browser and supported native hosts can be assembled from a shared scene.

[FFCrate documentation](/libraries/core/) · [Primary source](https://gtk-rs.org/gtk4-rs/stable/latest/docs/gtk4/)
