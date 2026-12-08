# Backdrop blur

Desenfoca el contenido detrás de un panel translúcido.

Plataformas - macOS , Windows y la web.

[Controles Storybook](/playground/components/backdrop-blur/) · [Ejemplo incorporado](/playground/embed/components/backdrop-blur/)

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

## Ejemplo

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

## Métodos

- `backdrop_blur` ( `f32` ) — Sampling radius in logical pixels.
- `background` ( `Color` ) — La sombra de la capa sobre el fondo borroso.
- `radius` ( `f32` ) — Redondeo del límite del panel.

### La capa medio transparente

Deslocar el nodo después de la imagen de fondo en Stack. El radio afecta el fondo detrás del nodo. La mitad transparente `background` sobre la deslizamiento mantiene la lectura de la firma.

### Verificación en escena

Cambiar el rayo en el ejemplo y comparar los detalles de la imagen por panel. Los nativos y los renderes Canvas utilizan los pixel ya dibujados, y los DOM utilizan un filtro de fondo.

[Rust API](/api/rust/ffcrate/struct.Node.html#method.backdrop_blur)
