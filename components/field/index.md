# Field

Give an input a label, help text and a validation message.

Platforms - macOS, Windows and the web.

[Storybook Controls](/playground/components/field/) · [Built-in example](/playground/embed/components/field/)

## JSX

```rust
use ffcrate::{ActionKind, Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let note = use_state(String::new);
    let edit = on(ActionKind::Change, |e| note.set(e, e.action.value.clone()));
    view! { <Field key={edit} action={edit} label="Party number" value={note.get().as_str()}/> }
}
```

## Example

```rust
use ffcrate::{ActionKind, Node, component, hooks::Scope, view};

#[component]
fn field(cx: &mut Scope<'_>) -> Node {
    let code = use_state(|| String::from("42"));
    let edit = on(ActionKind::Change, |e| {
        code.set(e, e.action.value.clone())
    });
    let valid = code.get().parse::<u64>().is_ok_and(|n| n > 0);
    view! {
        <Field key={edit} action={edit} label="Project number" required value={code.get().as_str()}
               help={if valid { "The positive whole number" } else { "" }}
               error={if valid { "" } else { "Enter a number more than zero." }}/>
    }
}
```

## Methods

- `new` (`(u64, u64, impl Into<String>)`) — Key, Change action and signature.
- `value / placeholder` (`impl Into<String>`) — Meaning and hint inside an empty field.
- `kind` (`InputKind`) — Text, numerical or calendar input to the DOM.
- `required / read_only / enabled` (`bool`) — Mandatory, accessible editing and activation.
- `help / error` (`impl Into<String>`) — Input hint or verification result.
- `multiline` (`() → Field`) — Selects a multi-line editor.

### Signature and status

Use Field to sign, suggest and error next to one field. in DOM the signature and description are linked to the item and `required` is transferred to the browser.

### Importance and Verification

Save the value in the model. Send `error` after checking. The error replaces the indication. `InputKind::Number` and `Date` select the type of one-sided field in DOM, and the native application verifies the line value in the scene.

[Rust API](/api/rust/ffcrate/struct.Field.html)
