# CommunityToolkit.Mvvm / Maui → FFCrate

Library · Needs an adapter

3,777 GitHub · CommunityToolkit.Mvvm stars at 2026-12-04. [Source of indicator](https://github.com/CommunityToolkit/dotnet)

## API mapping

| In the original draft | In the FFCrate |
| --- | --- |
| `ObservableObject, RelayCommand` | typed reduce and enabled |
| `WeakReferenceMessenger, ObservableValidator` | Picture, scope and explicit cleaning |

## Port the feature

Invent RelayCommand, ObservableProperty, messenger, behaviors, and platform extensions. Move commands to Action, properties to typed state, and subscriptions to clean hooks.

### ObservableObject and Teams

Express the generated setter as Rust, CanExecute from the model. Call the action ID command.

`reducer.rs`

```rust
use ffcrate::{Action, ActionKind, Model, Node, Scene, View, WindowCommand, view};

const ADD: u64 = 10;
const RESET: u64 = 11;
struct Counter;

impl Scene for Counter {
    fn view(&self, model: &Model, _: &View) -> Node {
        let count = model.get("count").parse::<u32>().unwrap_or_default();
        view! {
            <View class="p-6 gap-4 bg-canvas">
                <Text class="text-2xl text-primary" text={format!("Count {count}")} />
                <Button action={ADD} label="Add" />
                <Button action={RESET} label="Reset" />
            </View>
        }
    }

    fn update(&self, model: &mut Model, action: &Action, _: &mut Vec<WindowCommand>) {
        let current = model.get("count").parse::<u32>().unwrap_or_default();
        let next = match (action.kind, action.id) {
            (ActionKind::Press, ADD) => current.saturating_add(1),
            (ActionKind::Press, RESET) => 0,
            _ => return,
        };
        model.set("count", next.to_string());
    }
}
```

**Check your changes**

Check the action before and after the change.

### Messenger, validation and DI

Dilute the bus events and persisted snapshot. Put the form errors next to the fields and reset when editing.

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

Close the recipient of the event and repeat the publication.

[Example reference](/libraries/hooks/#api)

## Verify the result

Check out CanExecute, cancel async command, lifecycle subscriptions, and save focus after the transition.

## What FFCrate supports

Generators and XAML behavior toolkit do not run inside Rust.

[FFCrate documentation](/libraries/hooks/) · [Primary source](https://learn.microsoft.com/en-us/dotnet/communitytoolkit/)
