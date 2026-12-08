# Dialog

Keep keyboard focus inside a modal and return it to the trigger when the dialog closes.

Platforms - macOS, Windows and the web.

[Storybook Controls](/playground/components/dialog/) · [Built-in example](/playground/embed/components/dialog/)

## JSX

```rust
use ffcrate::{GlobalId, Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>, shown: bool, confirm: u64) -> Node {
    if shown {
        view! {
            <Dialog id={GlobalId::new(cx.action("finish"))} title="Complete the task?">
                <Button key={confirm} action={confirm} label="Complete."/>
            </Dialog>
        }
    } else {
        view! { <Spacer/> }
    }
}
```

## Example

```rust
use ffcrate::{GlobalId, Node, component, hooks::Scope, view};

#[component]
fn dialog(cx: &mut Scope<'_>) -> Node {
    let open = use_state(|| false);
    let show = on_press(|e| open.set(e, true));
    let close = on_press(|e| open.set(e, false));
    let layer = (*open.get()).then(|| {
        view! {
            <Dialog id={GlobalId::new(30)} title="Check the report?" on_dismiss={close}>
                <Button key={close} action={close} label="Done"/>
            </Dialog>
        }
    });
    view! {
        <View class="items-center">
            <Button key={show} action={show} label="Check the report" />
            {layer}
        </View>
    }
}
```

## Methods

- `new` (`GlobalId Title and content`) — Centers the modal bar and uses the title as a name.
- `on_dismiss` (`u64`) — Effect of the request for closure.
- `dismiss_on_outside` (`bool`) — Allows you to close the dialogue by clicking on the background.

### Confirmation or short form

Give the dialogue a specific title and two understandable commands. Open it from `Scene::update`. Storage, deletion and closing change one status value in the model.

### Focus and background

The open dialogue keeps the keyboard focus inside the modal layer. After closing, the focus returns to the element that opened it. Process `on_dismiss` to close Escape.

[Rust API](/api/rust/ffcrate/struct.Dialog.html)
