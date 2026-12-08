# Input

Edit one line of text and send changes to the scene.

Platforms - macOS, Windows and the web.

[Storybook Controls](/playground/components/input/) · [Built-in example](/playground/embed/components/input/)

## JSX

```rust
use ffcrate::{ActionKind, Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let value = use_state(String::new);
    let edit = on(ActionKind::Change, |e| value.set(e, e.action.value.clone()));
    view! { <Input key={edit} action={edit} text={value.get().as_str()} placeholder="Find an order."/> }
}
```

## Example

```rust
use ffcrate::{ActionKind, Node, component, hooks::Scope, view};

#[component]
fn input(cx: &mut Scope<'_>) -> Node {
    let query = use_state(String::new);
    let edit = on(ActionKind::Change, |e| {
        query.set(e, e.action.value.clone())
    });
    view! {
        <Column gap={9.0}>
            <Input key={edit} action={edit} accessible_name="Find a project" placeholder="Project" text={query.get().as_str()}/>
            <Text text={format!("Search: {}", query.get())}/>
        </Column>
    }
}
```

## Methods

- `key / action` (`u64`) — Stable editor key and event ID.
- `text / placeholder` (`impl Into<String>`) — Meaning in the construction of the scene and a hint in an empty field.
- `document` (`RichDocument`) — Formatted content in native and Canvas renderers.

### Shortly meaning

Use the order number, search and one-way note. Send `key` and `action`, so that the editing focuses and updates the required model field.

### Name and Event

Add `accessible_name` or use Field with a visible signature. When the direction of the scene receives `ActionKind::Change` with the text in `Action::value`. Enter can send a one-way field.

[Rust API](/api/rust/ffcrate/struct.Node.html#method.input)
