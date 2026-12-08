# Backdrop blur

Blur the content behind a translucent panel.

Platforms - macOS, Windows and the web.

[Storybook Controls](/playground/components/backdrop-blur/) · [Built-in example](/playground/embed/components/backdrop-blur/)

## JSX

```rust
use ffcrate::{Color, Node, component, hooks::Scope, view};

#[component]
fn example(_cx: &mut Scope<'_>, image: Node) -> Node {
    view! { <Stack height={125.0}>
        {image}
        <Column backdrop_blur={10.0} background={Color::rgba(34, 54, 76, 120)} padding={12.0}>
            <Text text="Updated"/>
        </Column>
    </Stack> }
}
```

## Example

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

## Methods

- `backdrop_blur` (`f32`) — Sampling radius in logical pixels.
- `background` (`Color`) — The shade of the layer over the blurred background.
- `radius` (`f32`) — Rounding of the panel boundary.

### Half transparent layer

Placing the nodes after the background image in Stack. The radius affects the background behind the nodes. Half-transparent `background` over the dismantling retains the readability of the signature.

### Check in the scene

Change the radius in the example and compare the image details by panel. The native and Canvas renderers use already drawn pixels, and DOM uses the background filter.

[Rust API](/api/rust/ffcrate/struct.Node.html#method.backdrop_blur)
