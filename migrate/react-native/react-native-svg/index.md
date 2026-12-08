# react-native-svg → FFCrate

Library · Partial coverage

8,020 GitHub stars at 2026-12-04. [Source of indicator](https://github.com/software-mansion/react-native-svg)

## API mapping

| In the original draft | In the FFCrate |
| --- | --- |
| `Svg, Path, Circle, viewBox` | Vector/Path or Typed Icons |
| `Defs, ClipPath, Mask, Animated Svg` | vector resource, motion or fallback |

## Port the feature

Disassemble viewBox, paths, strokes, fills, clips and gradients. Translate pictograms through Icon Studio, simple animated geometry to Vector, and check static complex drawings as resources.

### Geometry, tags and dimensions

Bring the coordinates to the target view box, color the semantic role, simple glyphs can be collected in font.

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

Compare bounds and color with two sizes.

[Example reference](/components/icon/)

### Masks, gradients and animation

Dynamic transform with animation of the node or trajectory. For masks and filters, confirm the render capabilities, if necessary, leave the resource raster.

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

Compare the edges of the mask and the behavior after changing the theme.

[Example reference](/libraries/animation/)

## Verify the result

Compare sizes and fill rule, embedded transformations and frames on two DPIs.

## What FFCrate supports

FFCrate does not import a full SVG scene graph on every native host.

[FFCrate documentation](/api/#ffcrate-graphics) · [Primary source](https://github.com/software-mansion/react-native-svg)
