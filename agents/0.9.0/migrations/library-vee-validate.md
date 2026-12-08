# VeeValidate → FFCrate

Library · Partial coverage

11,255 GitHub stars at 2026-12-04. [Source of indicator](https://github.com/logaretm/vee-validate)

## API mapping

| In the original draft | In the FFCrate |
| --- | --- |
| `useField, defineField, validateOnBlur` | Field and state of dirty/touched |
| `useForm, handleSubmit, useFieldArray` | Rust form model, stable keys, errors |

## Port the feature

Match Field and FieldArray with stable keys, path errors, and primary values. Select the dirty/touched model and send handler.

### Value of field, blur and validation

Keep the text and the resulting type separate. For blur, register the moment check rule.

`validation.rs`

```rust
use ffcrate::{ActionKind::*, Node, Semantic, component, hooks::Scope, view};

#[component]
fn amount(cx: &mut Scope<'_>) -> Node {
    let draft = use_state(String::new);
    let saved = use_state(|| 0u32);
    let value = draft.get().trim().parse::<u32>().ok().filter(|n| *n > 0);
    let edit = on(Change, |e| draft.set(e, e.action.value.clone()));
    let submit = on([Press, Submit], |e| {
        if let Some(value) = value {
            saved.set(e, value);
        }
    });
    let error = if value.is_some() {
        ""
    } else {
        "Enter a positive integer"
    };
    view! {
        <Form action={submit}>
            <Field action={edit} label="Quantity" value={draft.get()} error={error}/>
            <Button action={submit} label="Save" enabled={value.is_some()} semantic={Semantic::Submit}/>
            <Text text={format!("Saved {}", saved.get())}/>
        </Form>
    }
}
```

**Check your changes**

Enter the wrong value and check the reaction before and after the change of focus.

### Scheme, results and lists

Link server errors to the field ID, including recurring groups. Do a local check before submit.

`form.rs`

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

**Check your changes**

Remove the array element and make sure that errors remain with the correct record.

[Example reference](/components/form/)

## Verify the result

Remove the middle element of the array and make sure that the name, error and focus belong to the correct field.

## What FFCrate supports

Checks circuits and asynchronous responses are performed by the application model.

[FFCrate documentation](/components/form/) · [Primary source](https://vee-validate.logaretm.com/)
