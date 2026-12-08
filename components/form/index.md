# Form

Group fields and send their values in one submit action.

Platforms - macOS, Windows and the web.

[Storybook Controls](/playground/components/form/) · [Built-in example](/playground/embed/components/form/)

## JSX

```rust
use ffcrate::{ActionKind, Node, Semantic, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>, field: Node) -> Node {
    let submitted = use_state(|| false);
    let submit = on_press(|e| submitted.set(e, true));
    // Browser submit and the press handler share the submit action ID.
    let submit_dom = cx.on("submit", ActionKind::Submit, |e| submitted.set(e, true));
    view! { <Form action={submit_dom} gap={10.0}>
        {field}
        <Button key={submit} action={submit} label="sending" semantic={Semantic::Submit}/>
        <Text text={if *submitted.get() { "Done" } else { "The Black" }}/>
    </Form> }
}
```

## Example

```rust
use ffcrate::{ActionKind, Node, component, hooks::Scope, view};

#[component]
fn form(cx: &mut Scope<'_>) -> Node {
    let draft = use_state(String::new);
    let sent = use_state(String::new);
    let edit = on(ActionKind::Change, |e| {
        draft.set(e, e.action.value.clone())
    });
    let save = on_press(|e| sent.set(e, draft.get().clone()));
    view! {
        <Form gap={9.0}>
            <Field key={edit} action={edit} label="Comment" value={draft.get().as_str()}/>
            <Button key={save} action={save} label="sending" enabled={!draft.get().trim().is_empty()}/>
            <Text text={format!("Submitted: {}", sent.get())}/>
        </Form>
    }
}
```

## Methods

- `Node::form` (`() → Node`) — Semantic column with HTML form.
- `action` (`u64`) — Web form submission identifier.
- `Semantic::Submit` (`Semantic`) — The role of the button that sends the HTML form.

### Delivery

Enter the container `action` and note the button `Semantic::Submit`. In the web form sends `ActionKind::Submit`. In the Canvas and the native scene process the `Press` buttons and the `Submit` one-way field with the same storage scenario.

### Data and errors

Write the field lines from `ActionKind::Change` to the model. When sending, check the model, transfer the error to a specific Field and save the introduced text.

[Rust API](/api/rust/ffcrate/struct.Node.html#method.form)
