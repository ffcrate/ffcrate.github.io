# Spacer

Reserve a fixed space or let the spacer take the remaining space.

Platforms - macOS, Windows and the web.

[Storybook Controls](/playground/components/spacer/) · [Built-in example](/playground/embed/components/spacer/)

## JSX

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn example(_cx: &mut Scope<'_>) -> Node {
    view! {
        <Row>
            <Text text="Project ID"/>
            <Spacer flex={1.0}/>
            <Text text="42"/>
        </Row>
    }
}
```

## Example

```rust
use ffcrate::{Align, ColorRole, Node, hooks::Scope, view};

fn spacer(_cx: &mut Scope<'_>) -> Node {
    view! {
        <Row align={Align::Center}>
            <Text text="Report"/>
            <Spacer flex={1.0}/>
            <Text text="PDF" padding={7.0} background_role={ColorRole::Control}/>
        </Row>
    }
}
```

## Methods

- `width / height` (`f32`) — The size of the fixed interval.
- `flex` (`f32`) — Share of free space along the parent axis.

### Fixed place

Use `width(20.0)` between two Row items or `height(12.0)` inside a Column. Use `gap` when the whole group uses uniform spacing.

### Flexible place

One `flex(1.0)` between the headline and the button will move the button to the edge. Two flexible intervals with equal coefficients center the content among themselves.

[Rust API](/api/rust/ffcrate/struct.Node.html#method.spacer)
