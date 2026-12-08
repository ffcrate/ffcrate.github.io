# iced Canvas → FFCrate

APIs and standards · Partial coverage

## API mapping

| In the original draft | In the FFCrate |
| --- | --- |
| `canvas::Program, Frame, Geometry` | Vector/Canvas and the state of the scene |
| `Cursor, canvas::Cache, Program::update` | GestureDetector, state snapshot and explicit invalidation |

## Port the feature

Disassemble Program::draw/update, geometry cache and interaction mapping. Transfer the geometry to Vector/Canvas, link the boundaries to a specific viewport.

### Canvas programme and layers

Separate immutable paths and paint. For interactive graphics, keep transform in the model.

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

Compare the coordinates of nodes at resize and high DPI.

[Example reference](/components/icon/)

### Courier, cache and invalidation

Clarify the coordinate system inside the canvas. Disable the pattern when the data changes, not every time the cursor moves without action.

`gesture_detector.rs`

```rust
use ffcrate::{ActionKind, ColorRole, Gesture, Node, component, hooks::Scope, view};

#[component]
fn gesture_detector(cx: &mut Scope<'_>) -> Node {
    let distance = use_state(|| 0_i32);
    let drag = on(ActionKind::PanMove, |e| {
        distance.set(e, e.action.delta.x.round() as i32)
    });
    view! {
        <GestureDetector key={drag} action={drag} gestures={Gesture::PAN} height={98.0}
                         padding={15.0} background_role={ColorRole::AccentSoft} radius={9.0}>
            <Text text={format!("Drag horizontally: {} px", distance.get())}/>
        </GestureDetector>
    }
}
```

**Check your changes**

Check the hit test and cancel outside of Canvas.

[Example reference](/components/gesture-detector/)

## Verify the result

Check drag and zoom around the cursor, resize, redraw and cache clearing.

## What FFCrate supports

Its pipeline Iced and its paint backend remain incompatible with APIs.

[FFCrate documentation](/api/#ffcrate-graphics) · [Primary source](https://docs.iced.rs/iced/widget/canvas/index.html)
