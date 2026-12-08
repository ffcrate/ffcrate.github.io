# GLib / GObject → FFCrate

Library · Needs an adapter

1,778 GitHub · GLib mirror stars at 2026-12-04. [Source of indicator](https://github.com/GNOME/glib)

## API mapping

| In the original draft | In the FFCrate |
| --- | --- |
| `GObject properties, signal, notify` | Typed image and StoreSignal |
| `MainContext, idle_add, GTask` | team and worklet |

## Port the feature

Transfer your signal, MainContext, and GSource timers to the owner's lifecycle. Snapshot your fortune. Describe ownership flows and disconnect signals with FFI.

### Properties, notify and model

Separate GObject data from GLib ownership. Native adapter transmits the picture when you want notify, cleanup breaks the connection.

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

Check the initial reading and removal of the listener.

[Example reference](/libraries/hooks/#api)

### Basic cycle and background tasks

Save the GLib cycle to the old host if it's still serving the surface. Transfer large-scale tasks with a revoked ID.

`worklets.rs`

```rust
use ffcrate::{ActionKind, Node, component, hooks::Scope, view};

// Register the worker implementation under this ID in the host.
const PROGRAM: u64 = 39_202;

#[component]
fn calculate(cx: &mut Scope<'_>) -> Node {
    let status = use_state(|| "Idle".to_owned());
    let worker = use_worklet(PROGRAM);
    let run = on_press(|event| {
        status.set(event, "Running".to_owned());
        worker.spawn(event);
        worker.run(event, "48");
    });
    let cancel = on_press(|event| worker.cancel(event));
    cx.on_worklet(&worker, |event| match event.action.kind {
        ActionKind::WorkletProgress
        | ActionKind::WorkletSucceeded
        | ActionKind::WorkletFailed => status.set(event, event.action.value.clone()),
        ActionKind::WorkletCancelled => status.set(event, "Cancelled".to_owned()),
        _ => {}
    });
    view! {
        <View class="gap-2">
            <Text text={status.get()} />
            <Row class="gap-2">
                <Button action={run} label="Calculate" />
                <Button action={cancel} label="Cancel" />
            </Row>
        </View>
    }
}
```

**Check your changes**

Complete the window during the task and check the cleanup.

[Example reference](/libraries/hooks/#api)

## Verify the result

Check for GTask cancellation, timer deletion and no call after shutdown.

## What FFCrate supports

The main GLib cycle remains in the GTK host. FFCrate relies on its own OS cycles.

[FFCrate documentation](/libraries/worklets/) · [Primary source](https://docs.gtk.org/glib/)
