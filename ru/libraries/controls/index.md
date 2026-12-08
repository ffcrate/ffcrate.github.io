# Элементы управления

Собирайте формы из полей с подписями, кнопок, переключателей и списков с поиском.

Платформы — macOS · Windows · Web.

`Field` показывает подпись, подсказку и сообщение о проверке рядом с полем. Храните значение в модели или состоянии компонента.

Используйте `Select` для поиска и выбора одного или нескольких вариантов. Кнопку открытия и строки вариантов можно отрисовать самостоятельно.

## Быстрый старт

macOS или Windows · из корня репозитория

```sh
cargo run --locked --offline -p ffcrate-gallery
```

Откройте Controls, измените значение поля и нажмите Advance. Select показывает поиск и множественный выбор.

## JSX

```rust
use ffcrate::{CheckState, Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let done = use_state(|| false);
    let toggle = on_press(|e| done.update(e, |value| !value));
    let checked = *done.get();

    view! {
        <Column gap={9.0}>
            <Checkbox key={toggle} action={toggle} label="Verify item count" state={checked}/>
            <Checkbox key={12} action={0} label="Part of the operations are ready." state={CheckState::Mixed}/>
            <Checkbox key={13} action={0} label="Project complete" state={true} enabled={false}/>
        </Column>
    }
}
```

## использование

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let done = use_state(|| false);
    let toggle = on_press(|e| done.update(e, |value| !value));
    let checked = *done.get();

    view! {
        <Column gap={9.0}>
            <Checkbox key={toggle} action={toggle} label="Draft reviewed" state={checked}/>
            <Text text={if checked { "Ready to submit" } else { "Awaiting review" }}/>
        </Column>
    }
}
```

## Rust API

### Кнопки и состояния

- [`Button`](/api/rust/ffcrate/struct.Button.html) — Размер, вариант, доступность, загрузка и сенсорная зона.
- [`ButtonGroup`](/api/rust/ffcrate/struct.ButtonGroup.html) — Группа кнопок с независимыми действиями.
- [`Progress`](/api/rust/ffcrate/struct.Progress.html) — Измеряемая шкала или индикатор ожидания.

### Поля и выбор

- [`Field`](/api/rust/ffcrate/struct.Field.html) — Поле с подписью, подсказкой, типом ввода и ошибкой.
- [`Select`](/api/rust/ffcrate/struct.Select.html) — Одиночный или множественный выбор, поиск и собственное оформление.
- [`SelectState`](/api/rust/ffcrate/struct.SelectState.html) — Выбор, запрос и открытие меню.
- [`Checkbox`](/api/rust/ffcrate/struct.Checkbox.html) — Флажок с обычным и смешанным состоянием.
- [`RadioGroup`](/api/rust/ffcrate/struct.RadioGroup.html) — Взаимоисключающий выбор с клавиатурной навигацией.
- [`Switch`](/api/rust/ffcrate/struct.Switch.html) — Двухпозиционный переключатель.

## Ограничения

- Описание ошибки Field показывает состояние, заданное приложением. Проверку и правила сохранения выполняет ваша сцена.
