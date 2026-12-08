# SkiaSharp → FFCrate

Library · Needs an adapter

5,654 GitHub stars at 2026-12-04. [Source of indicator](https://github.com/mono/SkiaSharp)

## API mapping

| In the original draft | In the FFCrate |
| --- | --- |
| `SKCanvas, SKPath, SKPaint` | Vector, Node, built-in graphics |
| `SKSurface, shaders, ClipPath` | Canvas or a separate GPU adapter |

## Port the feature

Convert SKCanvas primitive commands, lay down resource preparation and pixel benchmarks, put complex effects and GPU shaders behind a separately tested surface.

### SKCanvas, paint and text

Separate the static path, the color and the text. Translate the vector geometry in parts, keeping the coordinate system.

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

Compare the exterior of the two DPIs.

[Example reference](/components/icon/)

### Surface, filters and clip

For complex clippings and filters, describe the minimum of possibilities. Use the built-in blur in the script that matches it.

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

Check the transparency and pruning at the edge of the layer.

[Example reference](/components/backdrop-blur/)

## Verify the result

Check for blur/clipping, text metrics, P3/sRGB, export and memory.

## What FFCrate supports

The rasterizer and SkiaSharp effects are not reused in Canvas FFCrate.

[FFCrate documentation](/api/#ffcrate-graphics) · [Primary source](https://learn.microsoft.com/en-us/dotnet/api/skiasharp)
