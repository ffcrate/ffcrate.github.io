# Gestures

Recognize taps, drags and multi-touch gestures. Combine recognizers and handle the phases your scene needs.

Platforms — macOS · Windows · Web.

Recognizers handle taps, long presses, pans, swipes, pinches and rotation. Set activation thresholds and choose which phases emit actions.

Let recognizers run together or compete for input. For a custom gesture, combine pointer events or consume the phases of a pan.

## Quick start

macOS or Windows · from the root of the repository

```sh
cargo run --locked --offline -p ffcrate-gallery
```

Check the gestures on the indicator area and horizontal movement limitations.

## JSX

```rust
use ffcrate::{ActionKind, ColorRole, Gesture, GestureConfig, Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let distance = use_state(|| 0_i32);
    let drag = on(ActionKind::PanMove, |e| {
        distance.set(e, e.action.delta.x.round() as i32)
    });
    let config = GestureConfig {
        pan_distance: 12.0,
        ..GestureConfig::default()
    };
    let label = format!("Horizontal offset: {} px", distance.get());

    view! {
        <GestureDetector key={drag} action={drag} gestures={Gesture::PAN} gesture_config={config}
                         height={98.0} padding={14.0} radius={10.0}
                         background_role={ColorRole::AccentSoft}>
            <Text wrap={true} text={label}/>
        </GestureDetector>
    }
}
```

## Usage

```rust
use ffcrate::{ActionKind, Gesture, GestureConfig, Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let distance = use_state(|| 0_i32);
    let drag = on(ActionKind::PanMove, |e| {
        distance.set(e, e.action.delta.x.round() as i32)
    });
    let config = GestureConfig {
        pan_distance: 12.0,
        ..GestureConfig::default()
    };
    let label = format!("Horizontal offset: {} px", distance.get());

    view! {
        <GestureDetector key={drag} action={drag} gestures={Gesture::PAN} gesture_config={config}
                         class="p-3 bg-accent-soft rounded-lg" height={80.0}>
            <Text text={label}/>
        </GestureDetector>
    }
}
```

## Rust API

### Identifiers

- [`Gesture`](/api/rust/ffcrate/struct.Gesture.html) - Press, pan, pinch, turn, fast swipe and hover.
- [`GestureDetector`](/api/rust/ffcrate/struct.GestureDetector.html) - Recognises gestures from pointer events.
- [`GestureConfig`](/api/rust/ffcrate/struct.GestureConfig.html) Limits on activation, speed, direction and number of pointers.
- [`GestureComposition`](/api/rust/ffcrate/enum.GestureComposition.html) Simultaneous or competitive recognition.

### Phases and events

- [`GestureEvent`](/api/rust/ffcrate/struct.GestureEvent.html) Moving, speed, scale, angle and phase.
- [`Node::on_gesture`](/api/rust/ffcrate/struct.Node.html#method.on_gesture) Separate action for the selected gesture and phase.
- [`Node::on_pointer`](/api/rust/ffcrate/struct.Node.html#method.on_pointer) - Subscription to the raw flow of the pointer.

## Limitations

- To check the animation, use the sensor device. When pan and spinning conflicts, set the axis limits.
