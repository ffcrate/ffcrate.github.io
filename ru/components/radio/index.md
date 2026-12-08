# Radio

Покажите один вариант в группе, где можно выбрать только один.

Платформы — macOS, Windows и веб.

[Storybook Контроль](/playground/components/radio/) · [Встроенный пример](/playground/embed/components/radio/)

## JSX

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn example(_cx: &mut Scope<'_>, selected: bool) -> Node {
    let choose = on_press(|e| e.model.set("section", "offset"));
    view! { <Radio key={choose} action={choose} label="Offset printing" checked={selected}/> }
}
```

## Пример

```rust
use ffcrate::{Align, Node, component, hooks::Scope, view};

#[component]
fn radio(cx: &mut Scope<'_>) -> Node {
    let selected = use_state(|| false);
    let choose = on_press(|e| selected.set(e, true));
    view! {
        <Column align={Align::Center}>
            <Radio key={choose} action={choose} label="Design" checked={*selected.get()}/>
        </Column>
    }
}
```

## Методы

- `new` (`(U64, U64, text and bool)`) — Ключ, действие, подпись и признак выбора.
- `enabled` (`bool`) — Можно ли активировать вариант.

### Один вариант

Radio рисует один пункт из набора. Для полного набора выберите RadioGroup, передайте каждому пункту ID и храните выбранный ID в модели.

### Отключённый пункт

Если действие недоступно, оставьте подпись видимой и задайте `enabled(false)`. В обработчике группы используйте `Action::target`.

[Rust API](/api/rust/ffcrate/struct.Radio.html)
