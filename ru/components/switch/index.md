# Switch

Включайте и выключайте настройку и сообщайте её текущее состояние.

Платформы — macOS, Windows и веб.

[Storybook Контроль](/playground/components/switch/) · [Встроенный пример](/playground/embed/components/switch/)

## JSX

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let sounds = use_state(|| true);
    let toggle = on_press(|e| sounds.update(e, |value| !value));
    view! { <Switch key={toggle} action={toggle} label="The sound of notifications" checked={*sounds.get()}/> }
}
```

## Пример

```rust
use ffcrate::{Align, Node, component, hooks::Scope, view};

#[component]
fn switch(cx: &mut Scope<'_>) -> Node {
    let enabled = use_state(|| true);
    let toggle = on_press(|e| enabled.update(e, |value| !value));
    view! {
        <Column align={Align::Center}>
            <Switch key={toggle} action={toggle} label="Automotive Update" checked={*enabled.get()}/>
        </Column>
    }
}
```

## Методы

- `new` (`(U64, U64, text and bool)`) — Ключ, действие, подпись и включённое состояние.
- `enabled` (`bool`) — Разрешает менять настройку.

### Немедленная настройка

Используйте для параметров вроде «Показывать оценки». При `Press` обновите булево значение в модели и примените настройку к остальному экрану.

### Устойчивое имя

Подпись описывает настройку при обоих положениях. В DOM значение объявляется отдельно через семантику переключателя.

[Rust API](/api/rust/ffcrate/struct.Switch.html)
