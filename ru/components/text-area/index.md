# TextArea

Вводите несколько строк. Поле растёт до заданной высоты, а длинный текст прокручивается внутри.

Платформы — macOS, Windows и веб.

[Storybook Контроль](/playground/components/text-area/) · [Встроенный пример](/playground/embed/components/text-area/)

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

## Пример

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

## Методы

- `height` (`f32`) — Начальная высота многострочной области.
- `text / document` (`String / RichDocument`) — Обычное или форматированное начальное содержимое.
- `action` (`u64`) — Обновление строки и события редактора по ключу.

### Длинный ввод

Выбирайте TextArea для многострочных комментариев. Обновляйте сохранённое значение через `Change`. Внутри Form используйте отдельную кнопку отправки, чтобы Enter оставался новой строкой.

### Форматированный сценарий

Передайте `RichDocument` для форматированного текста со ссылками и встроенными объектами в Canvas или нативной сцене. В DOM текстовая область использует HTML textarea.

[Rust API](/api/rust/ffcrate/struct.Node.html#method.text_area)
