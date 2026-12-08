# Popover

Show a panel with a heading and interactive content next to an anchor.

Platforms - macOS, Windows and the web.

[Storybook Controls](/playground/components/popover/) · [Built-in example](/playground/embed/components/popover/)

## JSX

```rust
use ffcrate::{GlobalId, Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>, anchor: u64, content: Node) -> Node {
    let id = GlobalId::new(cx.action("summary"));
    view! { <Popover id={id} anchor={anchor} label="Project summary">{content}</Popover> }
}
```

## Example

```rust
use ffcrate::{GlobalId, Node, component, hooks::Scope, view};

#[component]
fn popover(cx: &mut Scope<'_>) -> Node {
    let open = use_state(|| false);
    let trigger = on_press(|e| open.update(e, |value| !value));
    let dismiss = on_press(|e| open.set(e, false));
    let layer = (*open.get()).then(|| {
        view! {
            <Popover id={GlobalId::new(29)} anchor={trigger} label="Project Atlas" on_dismiss={dismiss}>
                <Text text="87 items completed"/>
            </Popover>
        }
    });
    view! {
        <View class="items-center">
            <Button key={trigger} action={trigger} label="Project details" />
            {layer}
        </View>
    }
}
```

## Methods

- `new` (`(GlobalId, key, name and other words Node`) — Self-layer, anchor, name and contents.
- `placement` (`Placement`) — Party relative to anchor.
- `on_dismiss` (`u64`) — Request to close the panel.

### Details next to the record

Show a short summary or related actions beside the button. Give the panel a title and compact content.

### state of layer

Keep the opening status in the scene and remove Popover by action `on_dismiss`. To confirm that requires a response before returning to the background, use Dialog.

[Rust API](/api/rust/ffcrate/struct.Popover.html)
