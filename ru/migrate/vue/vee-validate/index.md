# VeeValidate → FFCrate

Библиотека · Частичное покрытие

11 255 звёзд GitHub на 2026-12-04. [Источник показателя](https://github.com/logaretm/vee-validate)

## Соответствия API

| В исходном проекте | В FFCrate |
| --- | --- |
| `useField, defineField, validateOnBlur` | Field и состояние dirty/touched |
| `useForm, handleSubmit, useFieldArray` | Rust-модель формы, стабильные ключи, ошибки |

## Как перенести

Сопоставьте Field и FieldArray со стабильными ключами, ошибками по пути и первичными значениями. Выделите модель dirty/touched и обработчик отправки.

### Значение поля, blur и validation

Держите текст и результирующий тип раздельно. Для blur зарегистрируйте правило проверки нужного момента.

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

**Что проверить**

Введите неверное значение и проверьте реакцию до и после смены фокуса.

### Схема, результаты и списки

Свяжите ошибки сервера с ID поля, включая повторяющиеся группы. Перед submit выполните локальную проверку.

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

**Что проверить**

Удалите элемент массива и убедитесь, что ошибки остаются у правильной записи.

[Документация к примеру](/ru/components/form/)

## Проверка результата

Удалите средний элемент массива и убедитесь, что имя, ошибка и фокус принадлежат нужному полю.

## Что поддерживается в FFCrate

Проверки схем и асинхронных ответов выполняет модель приложения.

[Документация FFCrate](/ru/components/form/) · [Первоисточник](https://vee-validate.logaretm.com/)
