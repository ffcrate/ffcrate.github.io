# Icon

Отрисуйте глиф из типизированного набора иконок с выбранным размером и цветом.

Платформы — macOS, Windows и веб.

[Storybook Контроль](/playground/components/icon/) · [Встроенный пример](/playground/embed/components/icon/)

## JSX

```rust
use crate::ControlIcon;
use ffcrate::{IconSize, Node, component, hooks::Scope, view};

#[component]
fn example(_cx: &mut Scope<'_>) -> Node {
    view! {
        <Row gap={7.0}>
            <Icon glyph={ControlIcon::Checkmark} icon_size={IconSize::M}/>
            <Text text="Verified"/>
        </Row>
    }
}
```

## Пример

```rust
use crate::ControlIcon;
use ffcrate::{Align, ColorRole, IconSize, Node, hooks::Scope, view};

fn icon(_cx: &mut Scope<'_>) -> Node {
    view! {
        <Row align={Align::Center} gap={8.0}>
            <Icon glyph={ControlIcon::Checkmark} icon_size={IconSize::L} color_role={ColorRole::Positive}/>
            <Text text="Project ready"/>
        </Row>
    }
}
```

## Методы

- `Node::icon` (`impl IconGlyph`) — Значение enum из набора иконок.
- `icon_size` (`IconSize`) — Размер глифа от Xs до Xl.
- `color_role` (`ColorRole`) — Цвет монохромного глифа.

### Типизированный глиф

Импортируйте enum из сгенерированного пакета иконок и передайте конкретное значение в `Node::icon`. Тип хранит код символа и семейство шрифта, поэтому два набора можно использовать на одном экране.

### Цвет и доступное имя

`icon_size` выставляет размер и границы одновременно. Цвет задавайте ролью темы. Иконке без сопровождающего текста дайте имя либо поместите её в `Button::icon` с именем действия.

[Rust API](/api/rust/ffcrate/struct.Node.html#method.icon)
