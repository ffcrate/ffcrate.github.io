# Markdown

Convierte bloques y formato en línea compatibles entre Markdown y RichDocument.

Plataformas - Transformar a través de todas las plataformas. Un ejemplo de un editor en Canvas/ Wasm.

[Controles Storybook](/playground/components/markdown/) · [Ejemplo incorporado](/playground/embed/components/markdown/)

## JSX

```rust
use ffcrate::{Node, RichDocument, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>, source: &str) -> Node {
    let document = use_memo(source.to_owned(), || RichDocument::from_markdown(source));
    view! { <Text document={(*document).clone()} wrap={true}/> }
}
```

## Ejemplo

```rust
use ffcrate::{ActionKind, Node, RichDocument, component, hooks::Scope, view};

#[component]
fn markdown(cx: &mut Scope<'_>) -> Node {
    let source = use_state(|| String::from("**Project Atlas**\n\nThe draft is ready."));
    let edit = on(ActionKind::Change, |e| {
        source.set(e, e.action.value.clone())
    });
    let document = RichDocument::from_markdown(source.get());
    view! {
        <Column gap={10.0}>
            <Field key={edit} action={edit} label="Markdown" multiline value={source.get().as_str()}/>
            <Text document={document}/>
        </Column>
    }
}
```

## Métodos

- `from_markdown` ( `&str → RichDocument` ) — Lea los elementos de marcado soportados.
- `to_markdown` ( `&self → String` ) — Preserva la representación textual portable.

### Importación y exportación

Utilice Markdown para los títulos, listas, enlaces, secciones y enlaces a imágenes. En el ejemplo, el texto de origen cambia el documento en el campo inferior.

### Almacenamiento del documento

Conserva el RichDocument original para mantener colores, tamaños de fuente, widgets incrustados y recortes de imagen. Exporta Markdown para obtener una versión de texto portátil.

[Rust API](/api/rust/ffcrate/struct.RichDocument.html#method.from_markdown)
