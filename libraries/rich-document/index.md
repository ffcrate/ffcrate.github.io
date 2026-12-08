# Documents and Markdown

Edit styled text and inline images on native hosts. Import and export the supported Markdown syntax.

Platforms — macOS · Windows.

`RichDocument` stores formatting, images and inline objects. The native editor supports selection and undo.

Markdown conversion covers headings, lists, links, code and images. The browser host displays a text projection. Visual editing is available in the native editor.

## Quick start

macOS or Windows · from the root of the repository

```sh
cargo run --locked --offline -p ffcrate-gallery
```

Open Rich text for formating and Markdown for import and export.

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

### The document and Markdown

- [`RichDocument`](/api/rust/ffcrate/struct.RichDocument.html) A sequence of formatted fragments and inline elements.
- [`RichDocument::from_markdown`](/api/rust/ffcrate/struct.RichDocument.html#method.from_markdown) Creates a document from supported Markdown.
- [`RichDocument::to_markdown`](/api/rust/ffcrate/struct.RichDocument.html#method.to_markdown) Converts the document back to Markdown.
- [`TextStyle`](/api/rust/ffcrate/struct.TextStyle.html) The shape, color and size of the fragment.

### Editing and Investment

- [`RichCommand`](/api/rust/ffcrate/enum.RichCommand.html) Operations on allocation, formatting and history.
- [`InlineImage`](/api/rust/ffcrate/struct.InlineImage.html) - Built-in image with size, cropping and fit.
- [`ImageCrop`](/api/rust/ffcrate/struct.ImageCrop.html) - Rectangle trimming in the lobes of the original image.

## Limitations

- The semantic DOM host publishes a text projection. Pre-editing uses Canvas. Introductive layout and built-in widgets have restrictions when exporting in Markdown.
