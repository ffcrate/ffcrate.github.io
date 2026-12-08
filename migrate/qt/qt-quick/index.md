# Qt Quick / QML → FFCrate

UI-tulkit · Partial coating

301 stars GitHub · Qt Declarative at 2026-12-04. [Source of indicator](https://github.com/qt/qtdeclarative)

## API mapping

| In the original draft | In the FFCrate |
| --- | --- |
| `Item, Rectangle, anchors, property` | View, Parameters and Roles |
| `State, Transition, NumberAnimation` | Motion and Pose/Timing parameters |

## Port the feature

Rewrite properties, signals and timeline in Scene and transition. For property binding, calculate the value in the image, the existing Qt compositor leave for insulated surfaces.

### Components, binding and anchors

Transfer the dimensions and properties to explicit Rust inputs. Replace the Anchor dependencies with a layout where the geometry is confirmed by the test.

`layout.rs`

```rust
use ffcrate::{ColorRole, Node, Track, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let wide = use_state(|| true);
    let toggle = on_press(|e| wide.update(e, |value| !value));
    let columns = if *wide.get() {
        vec![Track::Pixels(108.0), Track::Fr(1.0)]
    } else {
        vec![Track::Fr(1.0)]
    };

    view! {
        <Column gap={12.0}>
            <Grid columns={columns} gap={8.0}>

                <Text text="Project Atlas" padding={9.0} radius={6.0} background_role={ColorRole::Control}/>
                <Text text="Design" padding={9.0} radius={6.0} background_role={ColorRole::Control}/>
                <Text text="Project Nova" padding={9.0} radius={6.0} background_role={ColorRole::Control}/>
                <Text text="Research" padding={9.0} radius={6.0} background_role={ColorRole::Control}/>
            </Grid>
            <Button key={toggle} action={toggle} label="Change column count"/>
        </Column>
    }
}
```

**Check your changes**

Change the width, compare the binding to the right border.

[Example reference](/libraries/layout/)

### States, Transitions and Behavior

Write down your entry state and posture, and what happens when you change your target. For a complex timeline, select a few transitions.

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

In the middle of the animation, change the goal and compare the result.

[Example reference](/libraries/animation/)

## Verify the result

Check the transition speed and reverse, QML layout dimensions, multi-touch, IME and focus.

## What FFCrate supports

QML interpreter and QWidget are not part of FFCrate.

[FFCrate documentation](/libraries/animation/) · [Primary source](https://doc.qt.io/qt-6/qtquick-index.html)
