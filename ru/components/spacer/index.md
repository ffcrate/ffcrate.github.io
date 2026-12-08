# Spacer

Оставьте зазор заданного размера или заполните свободное место в контейнере.

Платформы — macOS, Windows и веб.

[Storybook Контроль](/playground/components/spacer/) · [Встроенный пример](/playground/embed/components/spacer/)

## JSX

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn example(_cx: &mut Scope<'_>) -> Node {
    view! {
        <Row>
            <Text text="Project ID"/>
            <Spacer flex={1.0}/>
            <Text text="42"/>
        </Row>
    }
}
```

## Пример

```rust
use ffcrate::{Align, ColorRole, Node, hooks::Scope, view};

fn spacer(_cx: &mut Scope<'_>) -> Node {
    view! {
        <Row align={Align::Center}>
            <Text text="Report"/>
            <Spacer flex={1.0}/>
            <Text text="PDF" padding={7.0} background_role={ColorRole::Control}/>
        </Row>
    }
}
```

## Методы

- `width / height` (`f32`) — Размер фиксированного промежутка.
- `flex` (`f32`) — Доля свободного места вдоль оси родителя.

### Фиксированное место

Задайте `width(20.0)` между элементами Row или `height(12.0)` внутри Column. Если промежутки одинаковы для всей группы, используйте `gap`.

### Гибкое место

Один `flex(1.0)` между заголовком и кнопкой отодвинет кнопку к краю. Два гибких промежутка с равными коэффициентами центрируют содержимое между собой.

[Rust API](/api/rust/ffcrate/struct.Node.html#method.spacer)
