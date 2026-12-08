# wgpu → FFCrate

Library · Needs an adapter

18,702 GitHub stars at 2026-12-04. [Source of indicator](https://github.com/gfx-rs/wgpu)

## API mapping

| In the original draft | In the FFCrate |
| --- | --- |
| `Adapter, Surface, Device, Queue` | isolated GPU adapter |
| `RenderPass, shaders, textures` | Vector/Canvas, Image, native backend |

## Port the feature

Separate the interface from render pass, device limits, WGSL and colors. Move a simple Canvas, complex GPU renderer leave your own surface in the receiving application.

### Device, encoder and surface

Save control of the GPU on its host. The scene transmits commands and data, and the model doesn't store the Surface.

`host_command.rs`

```rust
enum Command {
    OpenOrder(u64),
    Cancel,
}

fn decode(name: &str, payload: &str) -> Option<Command> {
    match name {
        "open-order" => Some(Command::OpenOrder(payload.parse().ok()?)),
        "cancel" if payload.is_empty() => Some(Command::Cancel),
        _ => None,
    }
}
```

**Check your changes**

Play resize, device lost, and swapchain format change.

### Textures and Simple Effects

Calculate what you can express with the built-in graphics. Leave the Shaders with the arbitrary pipeline to the specialized module.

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

Compare alpha, color profile and frame time.

[Example reference](/components/backdrop-blur/)

## Verify the result

Check for context loss, surface re-creation, DPR, alpha, and graphics benchmarks on the target GPU.

## What FFCrate supports

Neither the WGSL interface nor the WebGPU backend are included in the FFCrate.

[FFCrate documentation](/api/#ffcrate-graphics) · [Primary source](https://wgpu.rs/)
