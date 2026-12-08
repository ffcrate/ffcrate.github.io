# React Hook Form → FFCrate

Library · Partial coverage

44,933 GitHub stars at 2026-12-04. [Source of indicator](https://github.com/react-hook-form/react-hook-form)

## API mapping

| In the original draft | In the FFCrate |
| --- | --- |
| `register, Controller, defaultValues` | Field, ActionKind:::Change, form model |
| `resolver, formState.errors, handleSubmit` | Rust-checking and return of errors in the fields |
| `useFieldArray, setFocus` | Stable Key Line, ElementRef |

## Port the feature

Match fields with Field/Input and form state. Move dirty/touched, synchronous and asynchronous errors, and assign string ID keys to the list.

### Registration and managed fields

Pass the same save callback. Both fields accept a positive decimal integer and enable Save only when the value is valid.

```tsx
import { useForm } from "react-hook-form";

export function Quantity({ save }: { save: (value: number) => void }) {
  const form = useForm<{ draft: string }>({ mode: "onChange", defaultValues: { draft: "" } });
  const valid = (draft: string) => /^\+?\d+$/.test(draft) && +draft > 0 && +draft <= 4_294_967_295;
  return <>
    <label>Quantity <input {...form.register("draft", { validate: valid })} /></label>
    <button disabled={!form.formState.isValid} onClick={form.handleSubmit(values => save(+values.draft))}>
      Save
    </button>
  </>;
}
```

`quantity_submit.rs`

```rust
use ffcrate::{ActionKind, Node, component, hooks::Scope, view};
#[component]
fn quantity_form(cx: &mut Scope<'_>, save: impl Fn(u32)) -> Node {
    let draft = use_state(String::new);
    let edit = on(ActionKind::Change, |e| draft.set(e, e.action.value.clone()));
    let value = draft.get().parse::<u32>().ok().filter(|value| *value > 0);
    let submit = on_press(|_| value.into_iter().for_each(save));
    view! {
        <View>
            <Field action={edit} label="Quantity" value={draft.get()}/>
            <Button action={submit} label="Save" enabled={value.is_some()}/>
        </View>
    }
}
```

**Check your changes**

Enter 0, invalid text, then 3. Check that Save is only enabled for 3 and calls save once.

### Rules, resolver and errors

Dissolve synchronous errors, remote validation and reaction to submit. When asynchronous, check the draft version.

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

Run two checks in a row. An outdated answer should not mark a new value.

[Example reference](/components/form/)

### Field arrays and focus

Choose the identity of the line that is different from its position. Store its value and errors along with the key, apply the focus after construction.

`use_element_ref.rs`

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn form(cx: &mut Scope<'_>) -> Node {
    let field = use_element_ref();
    let focus = on_press(|event| {
        field.focus(event.commands);
        field.select_all(event.commands);
    });
    view! {
        <View class="gap-2">
            <Input reference={field} placeholder="Order code" />
            <Button action={focus} label="Select code" />
        </View>
    }
}
```

**Check your changes**

Remove the first line and check for subsequent errors and focus.

[Example reference](/libraries/hooks/#api)

## Verify the result

Send empty values, delete the middle row of the array, and check for an outdated async validation response.

## What FFCrate supports

Controls and semantics are ready. The circuit engine, nested fields and automatic error mapping will require their own code.

[FFCrate documentation](/components/form/) · [Primary source](https://react-hook-form.com/)
