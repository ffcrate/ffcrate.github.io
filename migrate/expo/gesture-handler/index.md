# React Native Gesture Handler → FFCrate

Library · Partial coverage

6,810 GitHub stars at 2026-12-04. [Source of indicator](https://github.com/software-mansion/react-native-gesture-handler)

## API mapping

| In the original draft | In the FFCrate |
| --- | --- |
| `Gesture.Pan, activeOffsetX/Y, failOffsetX/Y` | `GestureDetector, GestureConfig` |
| `Gesture.Tap, LongPress, onFinalize` | Pan/Tap/LongPress and ActionKind |
| `Simultaneous, Race, Exclusive, Manual` | GestureConfig rules and custom machine |

## Port the feature

Remove the recognizers in GestureConfig, explicitly set the axes, allowable boundaries, multi-touch, priorities and active phases. For manual gesture, assemble the machine above the pointer events.

### Drag along one axis

Port the Pan gesture using the official range and translation rules. Set an X activation range, a Y failure range and one pointer. Apply total translation to the position saved at the previous successful drop. [Gesture Handler 2.x · Pan gesture](https://docs.swmansion.com/react-native-gesture-handler/docs/2.x/gestures/pan-gesture/)

```tsx
import { Gesture, GestureDetector, GestureHandlerRootView } from "react-native-gesture-handler";
import Animated, { useAnimatedStyle, useSharedValue } from "react-native-reanimated";

export function DragCard() {
  const x = useSharedValue(0);
  const origin = useSharedValue(0);
  const pan = Gesture.Pan()
    .activeOffsetX([-12, 12])
    .failOffsetY([-10, 10])
    .maxPointers(1)
    .onUpdate(event => { x.value = origin.value + event.translationX; })
    .onFinalize((event, success) => {
      if (success) origin.value += event.translationX;
      x.value = origin.value;
    });
  const position = useAnimatedStyle(() => ({ transform: [{ translateX: x.value }] }));

  return <GestureHandlerRootView style={{ flex: 1 }}>
    <GestureDetector gesture={pan}>
      <Animated.View style={[{ width: 64, height: 64, backgroundColor: "steelblue" }, position]} />
    </GestureDetector>
  </GestureHandlerRootView>;
}
```

`drag_horizontal.rs`

```rust
use ffcrate::{ActionKind::*, Gesture, Node, component, gesture_config, hooks::Scope, view};

#[component]
fn drag_horizontal(cx: &mut Scope<'_>) -> Node {
    let origin = use_state(|| 0.0f32);
    let offset = use_state(|| 0.0f32);
    let pan = on([PanMove, PanEnd, Cancel], |e| {
        let committed = *origin.get();
        let x = if e.action.kind == Cancel {
            committed
        } else {
            committed + e.action.delta.x
        };
        offset.set(e, x);
        if e.action.kind == PanEnd {
            origin.set(e, x);
        }
    });
    let config = gesture_config!(pan_activation_x: [-12.0, 12.0], pan_failure_y: [-10.0, 10.0], max_pointers: 1);
    view! {
        <GestureDetector action={pan} gestures={Gesture::PAN} gesture_config={config}
            translate={(*offset.get(), 0.0)} class="w-16 h-16 bg-blue-500"/>
    }
}
```

**Check your changes**

Move 8 points horizontally, then past 12. Try moving over 10 points vertically first. Drag again after a successful drop and cancel an active gesture. The card returns to its last committed position on cancel.

### Tap, long gesture and handlers

For a simple click, use Pressable. For a long time, pass the dedicated action and a separate response to the cancellation.

`pressable.rs`

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn pressable(cx: &mut Scope<'_>) -> Node {
    let done = use_state(|| false);
    let confirm = on_press(|e| done.update(e, |checked| !checked));
    let note = if *done.get() {
        "Verified"
    } else {
        "Press the card."
    };
    view! {
        <Pressable key={confirm} action={confirm} class="p-3 bg-accent-soft rounded-lg ripple">
            <Text text={note}/>
        </Pressable>
    }
}
```

**Check your changes**

Work out the usual tap, holding and dragging outside the area.

[Example reference](/components/pressable/)

### Competition and complex gestures

Make a table of competitors, phases, pointer captures and cancellations. Translate your own combinations like an automaton over events.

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

Press the second finger and cancel the gesture by closing the window, check exactly one result.

[Example reference](/components/gesture-detector/)

## Verify the result

Check Pan/Tap competition, Modal Window cancellation, pointer count, transform coordinates, and pointer loss.

## What FFCrate supports

The semantics of the combinations and the set of platform events are checked on each host. the JS code of the handlers is rewritten.

[FFCrate documentation](/libraries/gestures/) · [Primary source](https://docs.swmansion.com/react-native-gesture-handler/)
