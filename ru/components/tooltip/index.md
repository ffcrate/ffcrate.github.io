# Tooltip

Покажите короткую подсказку при наведении или фокусе с клавиатуры.

Платформы — macOS, Windows и веб.

[Storybook Контроль](/playground/components/tooltip/) · [Встроенный пример](/playground/embed/components/tooltip/)

## JSX

```rust
use ffcrate::{GlobalId, Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>, anchor: u64) -> Node {
    let id = GlobalId::new(cx.action("tooltip"));
    view! { <Tooltip id={id} anchor={anchor} text="Production in sheets"/> }
}
```

## Пример

```rust
use ffcrate::{Align, GlobalId, Node, hooks::Scope, view};

fn tooltip(_cx: &mut Scope<'_>) -> Node {
    view! {
        <Column align={Align::Center}>
            <Button key={31} action={0} label="DT"/>
            <Tooltip id={GlobalId::new(32)} anchor={31} text="Time spent on this task"/>
        </Column>
    }
}
```

## Методы

- `new` (`(GlobalId, u64, impl Into<String>)`) — ID подсказки, ключ якоря и текст.
- `Node::key` (`u64`) — Якорю передают стабильный явный ключ.

### Короткая дополнительная подсказка

Привяжите Tooltip к ключу кнопки, чтобы пояснить действие или единицу измерения. Инструкцию, необходимую для заполнения формы, разместите в видимом `Field::help`.

### Способы открыть

Наведите указатель или переведите фокус клавиатурой. Для интерактивного содержимого с кнопками и ссылками используйте Popover.

[Rust API](/api/rust/ffcrate/struct.Tooltip.html)
