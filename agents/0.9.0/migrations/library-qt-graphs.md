# Qt Graphs → FFCrate

Library · Partial coverage

## API mapping

| In the original draft | In the FFCrate |
| --- | --- |
| `GraphsView, LineSeries, ValueAxis` | ffcrate-charts and prepared series |
| `GraphsView gestures, Q3D scatter` | GestureDetector, 2D chart or GPU adapter |

## Port the feature

Attach series, axes, signatures, and user selection to ffcrate-chart types. Remove the dot aggregation from the component tree.

### Series, Axes and Legend

Transfer the series IDs, signatures and ranges from the graph to the model. Prepare the dots before calling the render.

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

Compare the range with the negative point and the empty series.

### Choices, spins and clues

Save selection and pan/zoom as separate actions. Keep the 3D view behind a specialized render.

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

Check the hit test and cancel movement on the edge.

[Example reference](/components/gesture-detector/)

## Verify the result

Compare ranges, data gaps, hover performance, and series length.

## What FFCrate supports

For three-dimensional graphs and specialized Qt shaders, provide your own surface.

[FFCrate documentation](/api/#ffcrate-charts) · [Primary source](https://doc.qt.io/qt-6/qtgraphs-index.html)
