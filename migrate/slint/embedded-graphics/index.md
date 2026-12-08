# embedded-graphics → FFCrate

Library · Needs an adapter

1,355 GitHub stars at 2026-12-04. [Source of indicator](https://github.com/embedded-graphics/embedded-graphics)

## API mapping

| In the original draft | In the FFCrate |
| --- | --- |
| `DrawTarget, PrimitiveStyle, PixelColor` | Vector/Canvas, hardware backend |
| `Display, OriginDimensions, framebuffer` | display-line |

## Port the feature

Select the display driver and convert the drawing operations into a Canvas implementation. Start with a small screen with stable keys and adjust the input, frame size and memory.

### Primitives, coordinates and color

Save resolution, geometry and bit format. The simplest icons can be expressed in common terms; check the output compatibility on the display.

`icon.rs`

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

**Check your changes**

Compare the edges of the figure and the alpha on the target palette.

[Example reference](/components/icon/)

### Frame, memory and adapter of the device

Determine the frame format and the order of the driver calls. You will experience the interaction of one pilot screen before you change the rest of the UI.

`host_command.rs`

```rust
enum Command {
    OpenOrder(u64),
    Cancel,
}

fn decode(name: &str, payload: &str) -> Option<Command> {
    match name {
        "open-order" => Some(Command::OpenOrder(payload.parse().ok()?)),
        "cancel" if payload.is_empty() => Some(Command::Cancel),
        _ => None,
    }
}
```

**Check your changes**

Check the memory limitation and input without a window host.

## Verify the result

Measure the RAM, frame budget, and input response time on a specific board.

## What FFCrate supports

The board and framebuffer require their own host.

[FFCrate documentation](/libraries/core/) · [Primary source](https://docs.rs/embedded-graphics/latest/embedded_graphics/)
