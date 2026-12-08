# React Native Skia → FFCrate

Library · Partial coverage

8,799 GitHub stars at 2026-12-04. [Source of indicator](https://github.com/wcandillon/react-native-skia)

## API mapping

| In the original draft | In the FFCrate |
| --- | --- |
| `Canvas, Path, Group, Image` | `Vector/Canvas, Node::image` |
| `RuntimeEffect, Skia shader, backdrop` | Render commands, BackdropBlur, GPU adapter |

## Port the feature

Decompose Canvas into Path, images, text, clip and composition. Translate simple geometry to Vector/Canvas, check shaders in ffcrate-graphics and specific backend.

### Geometry, text and canvas

Disassemble the image into simple geometry, images, and text. Vector icons can be put as Vector or typed font.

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

Compare the image with another DPI and the font scale.

[Example reference](/components/icon/)

### Clipping, filters and shaders

For the built-in blur, check the boundaries and cost of redrawing. Runtime shader transfer to the supported backend or leave behind the GPU adapter.

`backdrop_blur.rs`

```rust
use ffcrate::{Align, Color, ImageFit, Node, component, hooks::Scope, view};

#[component]
fn backdrop_blur(cx: &mut Scope<'_>) -> Node {
    let blur = use_state(|| true);
    let toggle = on_press(|e| blur.update(e, |value| !value));
    view! {
        <Stack height={150.0}>
            <Image src="/assets/preview/press.png" fit={ImageFit::Cover}/>
            <Column align={Align::Center} padding={20.0}>
                <Column padding={10.0} radius={8.0} backdrop_blur={if *blur.get() { 12.0 } else { 0.0 }}
                        background={Color::rgba(49, 70, 93, 100)}>
                    <Button key={toggle} action={toggle} label="The background effect"/>
                </Column>
            </Column>
        </Stack>
    }
}
```

**Check your changes**

Take a scroll shot and compare the limits of the effect.

[Example reference](/components/backdrop-blur/)

## Verify the result

Check the benchmarks on different DPIs, color profile, text scale and frame budget.

## What FFCrate supports

The full Skia API, SVG effects and cross-platform runtime shaders are not provided.

[FFCrate documentation](/api/#ffcrate-graphics) · [Primary source](https://github.com/Shopify/react-native-skia)
