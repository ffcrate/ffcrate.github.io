# Motion → FFCrate

Library · Partial coverage

36,057 GitHub stars at 2026-12-04. [Source of indicator](https://github.com/motiondivision/motion)

## API mapping

| In the original draft | In the FFCrate |
| --- | --- |
| `motion.div, variants, transition` | `Motion, Pose, Timing` |
| `AnimatePresence, layoutId` | Presence, Hero, Stable Keys |
| `drag, MotionValue, useReducedMotion` | `GestureDetector, Motion, ReduceMotion` |

## Port the feature

Separate gestures, transitions, layout and presence. Transfer properties to Motion/Pose/Timing, shared layout to Hero, mount/unmount to lifecycle animation.

### Animate, variants and transitions

Write down your initial and final postures, duration and easing. When you change your target, measure your movement from your current position.

`animation.rs`

```rust
use ffcrate::{Animate, ColorRole, Easing, Node, Transition, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let open = use_state(|| false);
    let toggle = on_press(|e| open.update(e, |value| !value));
    let width = if *open.get() { 210.0 } else { 42.0 };
    let motion = Transition::new(Animate::Width, 260).easing(Easing::EaseInOut);

    view! {
        <Column align={ffcrate::Align::Start} gap={12.0}>
            <Spacer key={31} width={width} height={40.0} radius={8.0}
                    background_role={ColorRole::Accent} transition={motion}/>
            <Button key={toggle} action={toggle} label="Expand / collapse"/>
        </Column>
    }
}
```

**Check your changes**

Interrupt the transition in the middle and change the target.

[Example reference](/libraries/animation/)

### AnimatePresence and shared layout

Link care to the life cycle of the layer, and the common object to a stable identity. Animation of disappearance requires you to keep the knot for the transition.

`layers.rs`

```rust
use ffcrate::{ActionKind, Align, ColorRole, GlobalId, Layer, Node, Placement, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let draft = use_state(String::new);
    let floating = use_state(|| false);
    let move_it = on_press(|e| floating.update(e, |value| !value));
    let edit = on(ActionKind::Change, |e| {
        draft.set(e, e.action.value.clone())
    });
    let layer = (*floating.get()).then(|| Layer::anchored(move_it, Placement::Below));

    view! {
        <Column gap={9.0} align={Align::Start}>
            <Button key={move_it} action={move_it} label="Move draft"/>
            <Portal id={GlobalId::new(16)} layer={layer}>
                <Input key={edit} action={edit} width={212.0} text={draft.get().as_str()}
                       placeholder="Write a note" background_role={ColorRole::Field}
                       border_role={ColorRole::Border} radius={6.0}/>
            </Portal>
        </Column>
    }
}
```

**Check your changes**

Close and immediately open the layer, check the absence of unnecessary installation.

[Example reference](/libraries/layers/)

### Drag, motion values and reduced motion

In the gesture, describe the limits and the owner of the scrolling, in the animation, interpolation and cessation. Consider the system preference for movement.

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

Slowly pull diagonally, cancel and repeat with reduced motion.

[Example reference](/components/gesture-detector/)

## Verify the result

Check the reverse in the middle of the transition, the completion at the change of route and reduced motion.

## What FFCrate supports

The engine needs manual transfer of timings, measurements and MotionValue.

[FFCrate documentation](/libraries/animation/) · [Primary source](https://motion.dev/docs/react-layout-animations)
