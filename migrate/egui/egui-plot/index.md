# egui_plot → FFCrate

Library · Partial coverage

494 GitHub stars at 2026-12-04. [Source of indicator](https://github.com/emilk/egui_plot)

## API mapping

| In the original draft | In the FFCrate |
| --- | --- |
| `PlotPoints, Line, Legend` | ffcrate-charts and prepared series |
| `PlotUi, PlotBounds, allow_zoom` | GestureDetector, Graphic Parameters, Tooltip |

## Port the feature

Translate series, viewport, and zoom into ffcrate-charts. Put snap/hover and legend into events, map the coordinate system.

### Series, axes and signatures

Dilute the stable series IDs and the current axle settings. Transmit the numbers to the graph after calculating and filtering the domain model.

`typed_state.rs`

```rust
#[derive(Clone, Debug, Default, PartialEq, Eq)]
struct Orders {
    selected: Option<u64>,
}

enum Message {
    Select(u64),
    Leave,
}

fn reduce(state: &mut Orders, message: Message) {
    state.selected = match message {
        Message::Select(id) => Some(id),
        Message::Leave => None,
    };
}
```

**Check your changes**

Compare point order, range, and data break behavior.

### Pan, zoom and tooltip

Set the rules for scale/translate and scroll compatibility. Signature format is tied to scale and locale.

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

Check the wheel/drag, reset and empty range.

[Example reference](/components/gesture-detector/)

## Verify the result

Check values at range boundaries, prompt accuracy, magnification, reset, NaN and long series.

## What FFCrate supports

Graphic types and GPU performance need to be compared to the user’s exact scenario.

[FFCrate documentation](/api/#ffcrate-charts) · [Primary source](https://docs.rs/egui_plot/latest/egui_plot/)
