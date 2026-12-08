# Stack

Superpón hijos, por ejemplo una etiqueta sobre una imagen.

Plataformas - macOS , Windows y la web.

[Controles Storybook](/playground/components/stack/) · [Ejemplo incorporado](/playground/embed/components/stack/)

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

## Ejemplo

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

## Métodos

- `child / children` ( `Node / collection Node` ) — añade capas desde el fondo hasta la parte superior.
- `width / height` ( `f32` ) — área de sobreposición disponible en píxeles lógicos.

### Orden de dibujo

Ponga la imagen en el primer lugar y el panel de información en el segundo núcleo. El núcleo posterior se dibuja sobre el anterior.

### Impuesto local

El tamaño Stack se puede ajustar a través de `width` y `height`. Para la capa que debe fijarse en el botón sobre toda la escena, utilice Popup.

[Rust API](/api/rust/ffcrate/struct.Node.html#method.stack)
