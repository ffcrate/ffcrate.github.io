# Icon

Render a glyph from a typed icon set with your chosen size and color.

Platforms - macOS, Windows and the web.

[Storybook Controls](/playground/components/icon/) · [Built-in example](/playground/embed/components/icon/)

## JSX

```rust
use crate::ControlIcon;
use ffcrate::{IconSize, Node, component, hooks::Scope, view};

#[component]
fn example(_cx: &mut Scope<'_>) -> Node {
    view! {
        <Row gap={7.0}>
            <Icon glyph={ControlIcon::Checkmark} icon_size={IconSize::M}/>
            <Text text="Verified"/>
        </Row>
    }
}
```

## Example

```rust
use crate::ControlIcon;
use ffcrate::{Align, ColorRole, IconSize, Node, hooks::Scope, view};

fn icon(_cx: &mut Scope<'_>) -> Node {
    view! {
        <Row align={Align::Center} gap={8.0}>
            <Icon glyph={ControlIcon::Checkmark} icon_size={IconSize::L} color_role={ColorRole::Positive}/>
            <Text text="Project ready"/>
        </Row>
    }
}
```

## Methods

- `Node::icon` (`impl IconGlyph`) — The value of enum from a set of icons.
- `icon_size` (`IconSize`) — Glyph size from Xs to Xl.
- `color_role` (`ColorRole`) — The color of monochrome glyph.

### Typed Glyph

Import enum from the generated icon package and transfer the specific value to `Node::icon`. Type saves the symbol code and font family, so two sets can be used on one screen.

### Color and Available Name

`icon_size` shows size and boundaries at the same time. Color set the role of the theme. The icon without accompanying text give a name or place it in `Button::icon` with the name of action.

[Rust API](/api/rust/ffcrate/struct.Node.html#method.icon)
