# Диспетчер клавиатуры FFCrate

Библиотека · Можно перенести

3 769 звёзд GitHub на 2026-12-04. [Источник показателя](https://github.com/kirillzyusko/react-native-keyboard-controller)

## Соответствия API

| В исходном проекте | В FFCrate |
| --- | --- |
| `KeyboardStickyView, KeyboardChatScrollView` | `KeyboardStickyView, KeyboardChatScrollView` |
| `KeyboardAwareScrollView, useKeyboardHandler` | `ScrollView, KeyboardStickyView, viewport` |

## Как перенести

Соберите форму на KeyboardStickyView, для чата используйте KeyboardChatScrollView. Сохраните якорь списка при добавлении сообщений и ограничьте рост поля.

### Липкий композер и чат

Установите единственного владельца компенсации клавиатуры. Сообщения и draft передавайте по стабильным ключам.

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

**Что проверить**

Фокус внизу, интерактивное скрытие и доскролл проверьте на iOS и Android.

### Форма и сложные поля

Для клавиатурных событий используйте измерения хоста, рост поля ограничьте высотой. Отдельно проверьте вложенную прокрутку текстового поля.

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

**Что проверить**

Введите много строк внизу формы и прокрутите внутри поля.

[Документация к примеру](/ru/components/text-area/)

## Проверка результата

Проверьте плавный подъём на обоих мобильных хостах, смену IME, интерактивное скрытие и поворот устройства.

## Что поддерживается в FFCrate

Учитывайте поведение клавиатуры конкретной ОС и версию host API.

[Документация FFCrate](/ru/libraries/controls/) · [Первоисточник](https://kirillzyusko.github.io/react-native-keyboard-controller/)
