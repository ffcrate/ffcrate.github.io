# Checkbox

Показывайте отмеченное, пустое или смешанное состояние, например у «Выбрать всё».

Платформы — macOS, Windows и веб.

[Storybook Контроль](/playground/components/checkbox/) · [Встроенный пример](/playground/embed/components/checkbox/)

## JSX

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let archived = use_state(|| false);
    let toggle = on_press(|e| archived.update(e, |value| !value));
    view! { <Checkbox key={toggle} action={toggle} label="Enable the archive" state={*archived.get()}/> }
}
```

## Пример

```rust
use ffcrate::{Align, CheckState, Node, component, hooks::Scope, view};

#[component]
fn checkbox(cx: &mut Scope<'_>) -> Node {
    let checked = use_state(|| false);
    let toggle = on_press(|e| checked.update(e, |value| !value));
    view! {
        <Column align={Align::Center} gap={9.0}>
            <Checkbox key={toggle} action={toggle} label="Verify item count" state={*checked.get()}/>
            <Checkbox key={41} action={0} label="Part of the operations are ready." state={CheckState::Mixed}/>
            <Checkbox key={42} action={0} label="The report is closed." state={true} enabled={false}/>
        </Column>
    }
}
```

## Методы

- `new` (`(u64, u64, text, impl Into<CheckState>)`) — Ключ, действие, подпись и состояние.
- `CheckState` (`Unchecked / Checked / Mixed`) — Три состояния индикатора. В DOM используются значения false, true и mixed.
- `enabled` (`bool`) — Доступность переключения.

### Независимый выбор

Храните галочку в модели. При `Press` пересчитайте значение и передайте его при следующем рендере. Несколько галочек в форме можно менять независимо.

### Смешанное состояние

Покажите `CheckState::Mixed` в заголовке списка, когда выбрана часть строк. Правило следующего нажатия определяет приложение, например выбрать все, если выбрана только часть.

[Rust API](/api/rust/ffcrate/struct.Checkbox.html)
