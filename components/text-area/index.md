# TextArea

Edit several lines, grow the editor up to a limit and scroll longer text within it.

Platforms - macOS, Windows and the web.

[Storybook Controls](/playground/components/text-area/) · [Built-in example](/playground/embed/components/text-area/)

## JSX

```rust
use ffcrate::{ActionKind, Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let comment = use_state(String::new);
    let edit = on(ActionKind::Change, |e| comment.set(e, e.action.value.clone()));
    view! { <TextArea key={edit} action={edit} height={120.0} text={comment.get().as_str()}/> }
}
```

## Example

```rust
use ffcrate::{ActionKind, Node, component, hooks::Scope, view};

#[component]
fn text_area(cx: &mut Scope<'_>) -> Node {
    let note = use_state(|| String::from("Review the layout\nCheck the item count"));
    let edit = on(ActionKind::Change, |e| {
        note.set(e, e.action.value.clone())
    });
    view! {
        <Column gap={8.0}>
            <Field key={edit} action={edit} label="Note of" multiline value={note.get().as_str()}/>
            <Text text={format!("Lines: {}", note.get().lines().count())}/>
        </Column>
    }
}
```

## Methods

- `height` (`f32`) — Initial height of the multi-line area.
- `text / document` (`String / RichDocument`) — Ordinary or formatted initial content.
- `action` (`u64`) — Update the editor's line and event by key.

### Long introduction

Select TextArea for multi-time comments. Updated value through `Change`. In the Form, use a separate send button so that Enter remains a new line.

### Formated scenario

Pass `RichDocument` for formatted text, links, and inline objects in Canvas or a native scene. In the DOM, the text area uses an HTML textarea.

[Rust API](/api/rust/ffcrate/struct.Node.html#method.text_area)
