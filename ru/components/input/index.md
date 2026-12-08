# Input

Редактируйте одну строку текста и передавайте изменения сцене.

Платформы — macOS, Windows и веб.

[Storybook Контроль](/playground/components/input/) · [Встроенный пример](/playground/embed/components/input/)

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

## Пример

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

## Методы

- `key / action` (`u64`) — Стабильный ключ редактора и ID события.
- `text / placeholder` (`impl Into<String>`) — Значение при построении сцены и подсказка в пустом поле.
- `document` (`RichDocument`) — Форматированное содержимое в нативном и Canvas-рендерерах.

### Короткое значение

Используйте для номера заказа, поиска и однострочной заметки. Передайте `key` и `action`, чтобы редактирование фокусировалось и обновляло нужное поле модели.

### Имя и событие

Добавьте `accessible_name` или используйте Field с видимой подписью. При правке сцена получает `ActionKind::Change` с текстом в `Action::value`. Enter может отправить однострочное поле.

[Rust API](/api/rust/ffcrate/struct.Node.html#method.input)
