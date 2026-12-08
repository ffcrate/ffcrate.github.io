# Editor de RichDocument

Edita texto con formato y objetos en línea en un campo nativo.

Las plataformas son macOS, Windows y Canvas/ Wasm.

[Controles Storybook](/playground/components/rich-editor/) · [Ejemplo incorporado](/playground/embed/components/rich-editor/)

## JSX

```rust
use ffcrate::{Node, RichDocument, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>, document: RichDocument) -> Node {
    let editor = cx.action("editor");
    view! { <TextArea key={editor} document={document} height={132.0}/> }
}
```

## Ejemplo

```rust
use ffcrate::{Node, RichDocument, TextStyle, hooks::Scope, view};

fn rich_editor(_cx: &mut Scope<'_>) -> Node {
    let document = RichDocument::new()
        .span(
            "Project Atlas",
            TextStyle {
                bold: Some(true),
                size: Some(17.0),
                ..TextStyle::default()
            },
        )
        .text("\nAdd a note to the draft.");
    view! {
        <TextArea key={25} height={110.0} document={document}
                  accessible_name="Formated note"/>
    }
}
```

## Métodos

- `span` ( `(text, TextStyle)` ) — Fragmento con color, tamaño y formato.
- `image / widget` ( `InlineImage / (Node, Size and text)` ) — Una imagen o nodo arbitrario dentro de una línea.
- `Node::document` ( `RichDocument` ) — Adjunta un documento a un campo de entrada o nodo de texto.

### Texto y objetos inline

Transmitir a un editor un documento con fragmentos habituales y formatos. `InlineImage` guarda el tamaño, el modo de inclinación y la zona de corte. `widget` insere el núcleo y describe su tamaño y suscripciones.

### La limpieza y la conservación

Almacenar la imagen `RichChange` junto con los datos de la reportaje. Los comandos `RichCommand` se utilizan para la separación y la edición del documento. Los cambios de separación se consideran en los bajas UTF-8 del texto lógico.

[Rust API](/api/rust/ffcrate/struct.RichDocument.html)
