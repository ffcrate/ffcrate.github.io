# Backdrop blur

Zeige den Inhalt hinter einem halbtransparenten Panel weichgezeichnet an.

Plattformen - macOS, Windows und das Web.

[Storybook-Steuerungen](/playground/components/backdrop-blur/) · [Eingebautes Beispiel](/playground/embed/components/backdrop-blur/)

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

## Beispiel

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

## Methoden

- `backdrop_blur` ( `f32` ) - Abtastradius in logischen Pixeln.
- `background` ( `Color` ) - Der Farbton der Schicht über dem unscharfen Hintergrund.
- `radius` ( `f32` ) - Rundung der Panelgrenze.

### Halb transparente Schicht

Verlegen Sie den Knoten nach dem Hintergrundbild in Stack. Die Strahlung beeinflusst den Hintergrund hinter der Knoten. Halbtransparent `background` über dem Schweiß hält die Lesbarkeit des Unterschriften.

### Überprüfung auf der Bühne

Ändern Sie den Radius im Beispiel und vergleichen Sie die Bilddetails nach dem Panel. Natine und Canvas-Renderer verwenden bereits geschilderte Pixel, und DOM verwendet Hintergrundfilter.

[Rust API](/api/rust/ffcrate/struct.Node.html#method.backdrop_blur)
