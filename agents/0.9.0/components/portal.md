# Portal

Move mounted content to a layer in the same window and retain its state with a stable GlobalId.

Platforms - macOS, Windows and the web.

[Storybook Controls](/playground/components/portal/) · [Built-in example](/playground/embed/components/portal/)

## JSX

```rust
use ffcrate::{GlobalId, Layer, Node, Placement, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>, anchor: u64, floating: bool, editor: Node) -> Node {
    let id = GlobalId::new(cx.action("editor"));
    let layer = floating.then(|| Layer::anchored(anchor, Placement::Below));
    view! { <Portal id={id} layer={layer}>{editor}</Portal> }
}
```

## Example

```rust
use ffcrate::{Align, GlobalId, Layer, Node, Placement, component, hooks::Scope, view};

#[component]
fn portal(cx: &mut Scope<'_>) -> Node {
    let floating = use_state(|| false);
    let move_it = on_press(|e| floating.update(e, |value| !value));
    let layer = (*floating.get()).then(|| Layer::anchored(move_it, Placement::Below));
    view! {
        <Column align={Align::Center} gap={12.0}>
            <Button key={move_it} action={move_it} label="Moving the field"/>
            <Portal id={GlobalId::new(34)} layer={layer}>
                <Input key={33} width={205.0} placeholder="Blackness at transfer"/>
            </Portal>
        </Column>
    }
}
```

## Methods

- `new` (`(GlobalId, impl Into<Node>)`) — Portable subtree ID and contents.
- `layer` (`Layer`) — Output in the predetermined position layer.
- `Layer::anchored / Layer::centered` (`(u64, Placement) / ()`) — Positioning relative to the anchor or center of the window.

### Transfer of the existing editor

Enter the blackjack, move it into a layer and back. Keep the same `GlobalId` and the keys inside the subway. What branch of the scene is now creating Portal, can change.

### The limit of identity

One `GlobalId` indicates one mounted subtree in the window. Select one output place on the picture. `Layer::anchored` connects the output content with the coating, and `Layer::centered` places it in the center.

[Rust API](/api/rust/ffcrate/struct.Portal.html)
