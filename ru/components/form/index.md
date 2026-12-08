# Form

Объедините поля и отправьте их значения одним действием.

Платформы — macOS, Windows и веб.

[Storybook Контроль](/playground/components/form/) · [Встроенный пример](/playground/embed/components/form/)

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

## Пример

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

## Методы

- `Node::form` (`() → Node`) — Колонка с семантикой HTML form.
- `action` (`u64`) — Идентификатор отправки веб-формы.
- `Semantic::Submit` (`Semantic`) — Роль кнопки, которая отправляет HTML-форму.

### Отправка

Задайте `action` контейнеру и отметьте кнопку `Semantic::Submit`. В вебе форма отправляет `ActionKind::Submit`. В Canvas и нативной сцене обработайте `Press` кнопки и `Submit` однострочного поля тем же сценарием сохранения.

### Данные и ошибки

Записывайте правки полей из `ActionKind::Change` в модель. При отправке проверьте модель, передайте ошибку конкретному Field и сохраните введённый текст.

[Rust API](/api/rust/ffcrate/struct.Node.html#method.form)
