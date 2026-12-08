# Keyboard Controller → FFCrate

Library · Can be moved

3,769 GitHub stars at 2026-12-04. [Source of indicator](https://github.com/kirillzyusko/react-native-keyboard-controller)

## API mapping

| In the original draft | In the FFCrate |
| --- | --- |
| `KeyboardStickyView, KeyboardChatScrollView` | `KeyboardStickyView, KeyboardChatScrollView` |
| `KeyboardAwareScrollView, useKeyboardHandler` | `ScrollView, KeyboardStickyView, viewport` |

## Port the feature

Collect the form on KeyboardStickyView, use KeyboardChatScrollView for chat. Save the list anchor when you add messages and limit the field growth.

### Sticky composer and chat

Identify the sole owner of the keyboard compensation, send messages and drafts to stable keys.

`keyboard.rs`

```rust
use ffcrate::{KeyboardChatScrollView, KeyboardStickyView, Node, view};

fn conversation(messages: impl IntoIterator<Item = Node>, draft: &str) -> Node {
    KeyboardChatScrollView::new(701, messages)
        .gap(6.0)
        .with_composer(KeyboardStickyView::new(
            view! { <Field key={702} action={703} label="Message" value={draft} /> },
        ))
        .into()
}
```

**Check your changes**

Focus below, interactive hiding and doscroll check on iOS and Android.

### Form and complex fields

For keyboard events, use host measurements, limit field growth to height. Separately check the nested scroll of the text field.

`text_area.rs`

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

**Check your changes**

Enter many lines at the bottom of the form and scroll inside the field.

[Example reference](/components/text-area/)

## Verify the result

Check the smooth lift on both mobile hosts, IME change, interactive concealment, and device rotation.

## What FFCrate supports

Consider the behavior of the keyboard of a particular OS and the host API version.

[FFCrate documentation](/libraries/controls/) · [Primary source](https://kirillzyusko.github.io/react-native-keyboard-controller/)
