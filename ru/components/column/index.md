# Column

Разместите элементы по вертикали и задайте общий зазор между ними.

Платформы — macOS, Windows и веб.

[Storybook Контроль](/playground/components/column/) · [Встроенный пример](/playground/embed/components/column/)

## JSX

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn example(_cx: &mut Scope<'_>) -> Node {
    view! {
        <View class="gap-2">
            <Text class="font-bold" text="Project" />
            <Text text="Printing site"/>
        </View>
    }
}
```

## Пример

```rust
use ffcrate::{Align, ColorRole, Node, hooks::Scope, view};

fn column(_cx: &mut Scope<'_>) -> Node {
    view! {
        <Column align={Align::Center} gap={8.0}>
            <Text bold={true} text="Project Atlas"/>
            <Text text="Design review"/>
            <Text color_role={ColorRole::Positive} text="Report is ready"/>
        </Column>
    }
}
```

## Методы

- `gap` (`f32`) — Расстояние между дочерними узлами в логических пикселях.
- `align` (`Align`) — Поперечное выравнивание дочерних узлов.
- `flex` (`f32`) — Доля свободного места, которую получает узел в родительском потоке.

### Вертикальный поток

Соберите подпись, поле ввода и подсказку в один блок. `gap` задаёт промежуток между соседями, а `padding` оставляет поля по краям всей колонки.

### Распределение места

Задайте `flex(1.0)` прокручиваемой части колонки, чтобы она заняла свободное место между верхней и нижней панелями. В колонке `Align` управляет горизонтальным выравниванием.

[Rust API](/api/rust/ffcrate/struct.Node.html#method.column)
