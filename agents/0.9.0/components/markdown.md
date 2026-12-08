# Markdown

Convert supported Markdown blocks and inline formatting to and from RichDocument.

Platforms - Transform across all platforms. An example of an editor in Canvas/Wasm.

[Storybook Controls](/playground/components/markdown/) · [Built-in example](/playground/embed/components/markdown/)

## JSX

```rust
use ffcrate::{Node, RichDocument, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>, source: &str) -> Node {
    let document = use_memo(source.to_owned(), || RichDocument::from_markdown(source));
    view! { <Text document={(*document).clone()} wrap={true}/> }
}
```

## Example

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

## Methods

- `from_markdown` (`&str → RichDocument`) — Reads supported Markdown elements.
- `to_markdown` (`&self → String`) — Preserves portable textual representation.

### Import and Export

Use Markdown for headlines, lists, links, assignments and images. In the example, the source text changes the document in the bottom field.

### The storage of the document

Keep the original RichDocument to retain colors, font sizes, embedded widgets, or image crops. Export Markdown for a portable text representation.

[Rust API](/api/rust/ffcrate/struct.RichDocument.html#method.from_markdown)
