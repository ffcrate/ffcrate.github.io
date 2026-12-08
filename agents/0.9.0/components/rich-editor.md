# RichDocument editor

Edit formatted text and inline objects in a native text field.

The platforms are macOS, Windows and Canvas/Wasm.

[Storybook Controls](/playground/components/rich-editor/) · [Built-in example](/playground/embed/components/rich-editor/)

## JSX

```rust
use ffcrate::{Node, RichDocument, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>, document: RichDocument) -> Node {
    let editor = cx.action("editor");
    view! { <TextArea key={editor} document={document} height={132.0}/> }
}
```

## Example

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

## Methods

- `span` (`(text, TextStyle)`) — Fragment with color, size and formatting.
- `image / widget` (`InlineImage / (Node, Size and text)`) — An image or arbitrary node within a line.
- `Node::document` (`RichDocument`) — Attaches a document to an input field or text node.

### Text and Inline Objects

Send to the editor a document with ordinary and formatted fragments. `InlineImage` saves size, shape mode and cutting area. `widget` inserts the nodes and describes its size and signature.

### Repair and preservation

Save the photo `RichChange` along with the report data. Commands `RichCommand` are applied to the issue and edit the document. The issue movements are considered in the UTF-8 bytes of logical text.

[Rust API](/api/rust/ffcrate/struct.RichDocument.html)
