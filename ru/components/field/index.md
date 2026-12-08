# Field

Добавьте к полю подпись, подсказку и сообщение об ошибке.

Платформы — macOS, Windows и веб.

[Storybook Контроль](/playground/components/field/) · [Встроенный пример](/playground/embed/components/field/)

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

## Пример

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

## Методы

- `new` (`(u64, u64, impl Into<String>)`) — Ключ, действие Change и подпись.
- `value / placeholder` (`impl Into<String>`) — Значение и подсказка внутри пустого поля.
- `kind` (`InputKind`) — Текстовый, числовой или календарный ввод в DOM.
- `required / read_only / enabled` (`bool`) — Обязательность, доступность редактирования и активации.
- `help / error` (`impl Into<String>`) — Подсказка при вводе или результат проверки.
- `multiline` (`() → Field`) — Выбирает многострочный редактор.

### Подпись и состояние

Используйте Field для подписи, подсказки и ошибки рядом с одним полем. В DOM подпись и описание связаны с элементом, а `required` передаётся браузеру.

### Значение и проверка

Храните значение в модели. Передавайте `error` после проверки. Ошибка заменяет подсказку. `InputKind::Number` и `Date` выбирают тип однострочного поля в DOM, а нативное приложение проверяет строковое значение в сцене.

[Rust API](/api/rust/ffcrate/struct.Field.html)
