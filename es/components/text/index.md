# Text

Muestra una etiqueta, un párrafo o un título con la fuente y el ajuste que requiera el diseño.

Plataformas - macOS , Windows y la web.

[Controles Storybook](/playground/components/text/) · [Ejemplo incorporado](/playground/embed/components/text/)

## JSX

```rust
use ffcrate::{Node, Semantic, component, hooks::Scope, view};

#[component]
fn example(_cx: &mut Scope<'_>, heading: &str) -> Node {
    view! { <Text semantic={Semantic::Heading(2)} font_size={22.0} bold={true} text={heading}/> }
}
```

## Ejemplo

```rust
use ffcrate::{Node, hooks::Scope, view};

fn text(_cx: &mut Scope<'_>) -> Node {
    view! {
        <Column gap={7.0}>
            <Heading level={2} text="Project summary" font_size={22.0} bold/>
            <Text text="Recent updates and activity by project" wrap/>
        </Column>
    }
}
```

## Métodos

- `text` ( `impl Into<String>` ) — Contenido del texto.
- `font / font_size / bold` ( `String / f32 / bool` ) — Auricular, tamaño y saturación.
- `wrap` ( `bool` ) — rompe el texto en varias líneas a lo largo del ancho del nodo.

### Tipografía

Utilice `heading(level)` para los títulos de documento y `label()` para el texto ordinario. `font_size`, `bold` y `color_role` gestionan el dibujo independientemente de la semántica HTML.

### Longa firma

Envuelve `wrap(true)` y da a los padres una anchura limitada. Seleccione el papel significativo de la color para que la firma mantenga el contraste necesario al cambiar el tema.

[Rust API](/api/rust/ffcrate/struct.Node.html#method.label)
