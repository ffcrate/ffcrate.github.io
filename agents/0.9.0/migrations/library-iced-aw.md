# iced_aw → FFCrate

Library · Partial coverage

694 GitHub stars at 2026-12-04. [Source of indicator](https://github.com/iced-rs/iced_aw)

## API mapping

| In the original draft | In the FFCrate |
| --- | --- |
| `Modal, FloatingElement, ContextMenu` | `Dialog, Popup, Portal` |
| `NumberInput, SelectionList, Tabs` | Field, Select, tab model |

## Port the feature

Disassemble the tabs, date picker, and card used. Compare settings and events with FFCrate components, and common design options with semantic roles.

### Modal and drop-down elements

Reduce visibility, anchor and closure to an explicit model. When you move the editor, save GlobalId.

`dialog.rs`

```rust
use ffcrate::{GlobalId, Node, component, hooks::Scope, view};

#[component]
fn dialog(cx: &mut Scope<'_>) -> Node {
    let open = use_state(|| false);
    let show = on_press(|e| open.set(e, true));
    let close = on_press(|e| open.set(e, false));
    let layer = (*open.get()).then(|| {
        view! {
            <Dialog id={GlobalId::new(30)} title="Check the report?" on_dismiss={close}>
                <Button key={close} action={close} label="Done"/>
            </Dialog>
        }
    });
    view! {
        <View class="items-center">
            <Button key={show} action={show} label="Check the report" />
            {layer}
        </View>
    }
}
```

**Check your changes**

Open on top of another panel and check for focus return.

[Example reference](/components/dialog/)

### NumberInput, SelectionList and Tabs

Move the number boundaries, step and initial state. Switch tabs as an action of a separate area.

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

Enter the value outside the permissible range and go back to the previous tab.

## Verify the result

Check the direction of the Tab, the size of the fields, the date selection by the arrows and the closure of the modal layer.

## What FFCrate supports

The widgets and the settings are different. Check the options separately.

[FFCrate documentation](/libraries/controls/) · [Primary source](https://github.com/iced-rs/iced_aw)
