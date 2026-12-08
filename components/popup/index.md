# Popup

Open a lightweight layer beside the control you use as an anchor.

Platforms - macOS, Windows and the web.

[Storybook Controls](/playground/components/popup/) · [Built-in example](/playground/embed/components/popup/)

## JSX

```rust
use ffcrate::{GlobalId, Node, Placement, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>, anchor: u64, shown: bool) -> Node {
    if shown {
        view! {
            <Popup id={GlobalId::new(cx.action("popup"))} anchor={anchor} placement={Placement::Below}>
                <Text text="Data ready."/>
            </Popup>
        }
    } else {
        view! { <Spacer/> }
    }
}
```

## Example

```rust
use ffcrate::{ColorRole, GlobalId, Node, component, hooks::Scope, view};

#[component]
fn popup(cx: &mut Scope<'_>) -> Node {
    let open = use_state(|| false);
    let trigger = on_press(|e| open.update(e, |value| !value));
    let dismiss = on_press(|e| open.set(e, false));
    let layer = (*open.get()).then(|| view! {
        <Popup id={GlobalId::new(28)} anchor={trigger} on_dismiss={dismiss}>
            <Text text="Design · Research · Writing" padding={12.0} background_role={ColorRole::Surface}/>
        </Popup>
    });
    view! {
        <View class="items-center">
            <Button key={trigger} action={trigger} label="Categories" />
            {layer}
        </View>
    }
}
```

## Methods

- `new` (`(GlobalId, u64, impl Into<Node>)`) — Stable layer ID, anchor key and contents.
- `placement` (`Placement`) — Preferred side of panel placement.
- `on_dismiss / pass_through_on_outside` (`u64 / bool`) — Closing action and external clique transmission.

### Anchoring to an element

Save the key of the button and show Popup when it is activated. The position is calculated relative to the visible area of the window. In the example, select the side and open the layer.

### Closing and external click

Handle `on_dismiss` to remove the layer from the tree on Escape or an outside click. `pass_through_on_outside(true)` lets the same click activate a neighboring element.

[Rust API](/api/rust/ffcrate/struct.Popup.html)
