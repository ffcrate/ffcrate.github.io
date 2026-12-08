# GSAP → FFCrate

Library · Partial coverage

31,767 GitHub stars at 2026-12-04. [Source of indicator](https://github.com/greensock/GSAP)

## API mapping

| In the original draft | In the FFCrate |
| --- | --- |
| `gsap.to/fromTo, timeline, reverse` | Motion, Timing, sequence of phases |
| `context.revert, ScrollTrigger, matchMedia` | scroll, viewport, lifecycle effect |

## Port the feature

Reduce timeline to key frames, repeat and time offsets. Replace DOM measurements with explicit coordinates. ScrollTrigger plots match viewport and scroll events.

### Timeline, fromTo and management

Decompose the timeline into postures and delays. Specify how the start is calculated when you cancel or reverse.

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

Restart the transition in the middle and make sure it is continuous.

[Example reference](/libraries/animation/)

### ScrollTrigger and cleanup

Link progress to actual offset. Subscriptions and animations clear when unmounting and changing conditions.

`use_effect.rs`

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn editor(cx: &mut Scope<'_>) -> Node {
    let field = use_element_ref();
    use_effect((), move |commands| {
        field.focus(commands);
        None
    });
    view! { <Input reference={field} placeholder="Draft" /> }
}
```

**Check your changes**

Scroll down, resize and return to your previous position.

[Example reference](/libraries/hooks/#api)

## Verify the result

Compare seek, reverse, completion callbacks and frames on the same timeline with reduced motion.

## What FFCrate supports

JS plugins GSAP and DOM scroll triggers require separate transfer.

[FFCrate documentation](/libraries/animation/) · [Primary source](https://gsap.com/docs/v3/)
