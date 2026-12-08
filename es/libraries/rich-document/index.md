# Documentos y Markdown

Edita texto con formato e imágenes en línea en entornos nativos. Importa y exporta la sintaxis Markdown compatible.

Plataformas — macOS · Windows .

`RichDocument` guarda formato, imágenes y objetos en línea. El editor nativo admite selección y deshacer.

La conversión Markdown admite títulos, listas, enlaces, código e imágenes. El entorno web muestra una representación de texto. La edición visual está disponible en el editor nativo.

## Inicio rápido

macOS o Windows · de la raíz del repositorio

```sh
cargo run --locked --offline -p ffcrate-gallery
```

Abre el texto rico para la edición de formatos y Markdown para la importación y la exportación.

## JSX

```rust
use ffcrate::{ActionKind, Node, RichDocument, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let source = use_state(|| String::from("**Ready** for review."));
    let edit = on(ActionKind::Change, |e| {
        source.set(e, e.action.value.clone())
    });
    let document = RichDocument::from_markdown(source.get());

    view! {
        <Column gap={11.0}>
            <Field key={edit} action={edit} label="Markdown" multiline value={source.get().as_str()}/>
            <Text wrap={true} document={document}/>
        </Column>
    }
}
```

## Usage

```rust
use ffcrate::{ActionKind, Node, RichDocument, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let source = use_state(|| String::from("**Ready** for review."));
    let edit = on(ActionKind::Change, |e| {
        source.set(e, e.action.value.clone())
    });
    let document = RichDocument::from_markdown(source.get());

    view! {
        <Column gap={8.0}>
            <Field key={edit} action={edit} label="Markdown" multiline value={source.get().as_str()}/>
            <Text wrap={true} text={document.plain_text()}/>
        </Column>
    }
}
```

## Rust API

### El documento y Markdown

- [`RichDocument`](/api/rust/ffcrate/struct.RichDocument.html) Una secuencia de fragmentos formateados y elementos de inline.
- [`RichDocument::from_markdown`](/api/rust/ffcrate/struct.RichDocument.html#method.from_markdown) Crea un documento de Markdown compatible.
- [`RichDocument::to_markdown`](/api/rust/ffcrate/struct.RichDocument.html#method.to_markdown) Vuelve el documento a Markdown.
- [`TextStyle`](/api/rust/ffcrate/struct.TextStyle.html) La forma, color y tamaño del fragmento.

### Editar y invertir

- [`RichCommand`](/api/rust/ffcrate/enum.RichCommand.html) Operaciones sobre asignación, formato e historia.
- [`InlineImage`](/api/rust/ffcrate/struct.InlineImage.html) - Imagen incorporada con tamaño, recortado y ajuste.
- [`ImageCrop`](/api/rust/ffcrate/struct.ImageCrop.html) - Recortar rectángulo en los lóbulos de la imagen original.

## Limitaciones

- El semántico DOM-host publica la proyección de texto. Previ editado utiliza Canvas. La edición arbitraria y los vidjetas incorporados tienen restricciones en la exportación en Markdown.
