# Row

Place children side by side and align them across the row.

Platforms - macOS, Windows and the web.

[Storybook Controls](/playground/components/row/) · [Built-in example](/playground/embed/components/row/)

## JSX

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn example(_cx: &mut Scope<'_>, caption: &str) -> Node {
    view! {
        <Row class="items-center gap-2">
            <Text text="Parts"/>
            <Spacer class="flex-1" />
            <Text text={caption}/>
        </Row>
    }
}
```

## Example

```rust
use ffcrate::{Align, ColorRole, Node, hooks::Scope, view};

fn row(_cx: &mut Scope<'_>) -> Node {
    view! {
        <Row align={Align::Center} gap={12.0}>
            <Text bold={true} text="Project Atlas"/>
            <Spacer flex={1.0}/>
            <Text color_role={ColorRole::Positive} text="in work"/>
        </Row>
    }
}
```

## Methods

- `align` (`Align`) — Vertical alignment within a row.
- `gap` (`f32`) — Interval between neighbouring elements.
- `child / children` (`Node / collection Node`) — The order of the elements corresponds to the order of addition.

### The horizontal flow

Place the characters, names and buttons along. For signatures with icons use `Align::Center`, so that elements of different heights have a common vertical middle.

### Adaptation by width

Enter the signature `flex(1.0).wrap(true)`, if it has to take the rest of the line and be carried. For several lines with common columns use Grid.

[Rust API](/api/rust/ffcrate/struct.Node.html#method.row)
