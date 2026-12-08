# GestureDetector

Report phases of a tap, pan, pinch or other configured gesture to the scene.

Platforms - macOS, Windows and the web.

[Storybook Controls](/playground/components/gesture-detector/) · [Built-in example](/playground/embed/components/gesture-detector/)

## JSX

```rust
use ffcrate::{ActionKind, Gesture, Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let offset = use_state(|| 0_f32);
    let drag = on(ActionKind::PanMove, |e| offset.set(e, e.action.delta.x));
    view! { <GestureDetector key={drag} action={drag} gestures={Gesture::PAN} class="p-4 bg-accent-soft">
        <Text text={format!("Shift: {:.0}", offset.get())}/>
    </GestureDetector> }
}
```

## Example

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

## Methods

- `Node::gestures` (`Gesture`) — Recognisable gesture mask for Node::detector.
- `gesture_config` (`GestureConfig`) — Activation conditions and composition.
- `on_gesture` (`(Gesture, GesturePhase, u64)`) — Action of a particular gesture and phase.
- `on_pointer` (`u64`) — Action for unprocessed pointer events.

### Recognition

Select a set of gestures for the surface. In the example, you can click, push, scal two indicators and long-touch. The scene receives an event with coordinates and, for appropriate gestures, speed or scale.

### Pords and composite gestures

`GestureConfig` sets the distance, delay, permissible axis range and order of competing detectors. Register the necessary phases through `on_gesture`. Transmit `on_pointer`, when a detector is needed over the raw phases of the indicator.

[Rust API](/api/rust/ffcrate/struct.GestureDetector.html)
