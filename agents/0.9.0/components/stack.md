# Stack

Place children above one another, such as a label on an image.

Platforms - macOS, Windows and the web.

[Storybook Controls](/playground/components/stack/) · [Built-in example](/playground/embed/components/stack/)

## JSX

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn example(_cx: &mut Scope<'_>, artwork: Node, label: Node) -> Node {
    view! {
        <Stack height={168.0}>
            {artwork}
            {label}
        </Stack>
    }
}
```

## Example

```rust
use ffcrate::{Align, ColorRole, ImageFit, Node, hooks::Scope, view};

fn stack(_cx: &mut Scope<'_>) -> Node {
    view! {
        <Stack height={140.0}>
            <Image src="/assets/preview/press.png" fit={ImageFit::Cover}/>
            <Column padding={12.0} align={Align::Start}>
                <Text text="Project Atlas" padding={8.0} radius={8.0} background_role={ColorRole::Surface}/>
            </Column>
        </Stack>
    }
}
```

## Methods

- `child / children` (`Node / collection Node`) — Adds layers from the bottom to the top.
- `width / height` (`f32`) — Available overlay area in logical pixels.

### Order of drawing

Place the image first and the information panel with the second substernal nod. The later nod is drawn above the early.

### Local taxation

The size Stack can be set through `width` and `height`. For the layer that must be fixed at the button over the whole scene, use Popup.

[Rust API](/api/rust/ffcrate/struct.Node.html#method.stack)
