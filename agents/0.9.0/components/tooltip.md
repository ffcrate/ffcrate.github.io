# Tooltip

Show a short hint when a control is hovered or receives keyboard focus.

Platforms - macOS, Windows and the web.

[Storybook Controls](/playground/components/tooltip/) · [Built-in example](/playground/embed/components/tooltip/)

## JSX

```rust
use ffcrate::{GlobalId, Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>, anchor: u64) -> Node {
    let id = GlobalId::new(cx.action("tooltip"));
    view! { <Tooltip id={id} anchor={anchor} text="Production in sheets"/> }
}
```

## Example

```rust
use ffcrate::{Align, GlobalId, Node, hooks::Scope, view};

fn tooltip(_cx: &mut Scope<'_>) -> Node {
    view! {
        <Column align={Align::Center}>
            <Button key={31} action={0} label="DT"/>
            <Tooltip id={GlobalId::new(32)} anchor={31} text="Time spent on this task"/>
        </Column>
    }
}
```

## Methods

- `new` (`(GlobalId, u64, impl Into<String>)`) — Tip ID, anchor key and text.
- `Node::key` (`u64`) — A stable, explicit key is transmitted to the anchor.

### A short additional clue

Link Tooltip to the button key to explain the action or measurement unit. The instructions required to fill out the form are placed in visible `Field::help`.

### Ways to Open

Show the indicator or turn the focus by keyboard. To interact with the buttons and links, use Popover.

[Rust API](/api/rust/ffcrate/struct.Tooltip.html)
