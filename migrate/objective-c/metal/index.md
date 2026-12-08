# Metal → FFCrate

APIs and Standards Need an Adapter

## API mapping

| In the original draft | In the FFCrate |
| --- | --- |
| `MTLDevice, CAMetalLayer, MTLTexture` | Render resources and a separate GPU host |
| `MTLRenderPipelineState, Metal shader` | Vector/compositor or GPU adapter |

## Port the feature

Separate resources, render passes, shaders and synchronization. Transfer the basic applications to Vector/GlView, save your own Metal pipeline as a platform surface.

### Device, surfaces and textures

Save the native Surface owner if the scene requires Metal commands. Pass clear commands and sizes, and link resource release to the host.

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

Check for surface loss and size change without leakage.

### Filters and visual compatibility

To blur, try the built-in effect, for your own shaders, fix the inputs and leave the backend.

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

Compare transparency and scale on a regular and Retina display.

[Example reference](/components/backdrop-blur/)

## Verify the result

Compare frame, color format, resource release order, and switch between foreground/background.

## What FFCrate supports

There is no common Metal shaders converter or stable full GPU API for all hosts.

[FFCrate documentation](/api/#ffcrate-graphics) · [Primary source](https://developer.apple.com/documentation/metal)
