# Row

Разместите элементы рядом и выровняйте их по высоте строки.

Платформы — macOS, Windows и веб.

[Storybook Контроль](/playground/components/row/) · [Встроенный пример](/playground/embed/components/row/)

## JSX

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn example(_cx: &mut Scope<'_>, caption: &str) -> Node {
    view! {
        <Row class="items-center gap-2">
            <Text text="Parts"/>
            <Spacer class="flex-1" />
            <Text text={caption}/>
        </Row>
    }
}
```

## Пример

```rust
use ffcrate::{Align, ColorRole, Node, hooks::Scope, view};

fn row(_cx: &mut Scope<'_>) -> Node {
    view! {
        <Row align={Align::Center} gap={12.0}>
            <Text bold={true} text="Project Atlas"/>
            <Spacer flex={1.0}/>
            <Text color_role={ColorRole::Positive} text="in work"/>
        </Row>
    }
}
```

## Методы

- `align` (`Align`) — Вертикальное выравнивание внутри строки.
- `gap` (`f32`) — Промежуток между соседними элементами.
- `child / children` (`Node / collection Node`) — Порядок элементов соответствует порядку добавления.

### Горизонтальный поток

Размещайте рядом значок, название и кнопки. Для подписей с иконками используйте `Align::Center`, чтобы элементы разной высоты имели общую вертикальную середину.

### Адаптация по ширине

Задайте подписи `flex(1.0).wrap(true)`, если она должна занять остаток строки и переноситься. Для нескольких строк с общими колонками используйте Grid.

[Rust API](/api/rust/ffcrate/struct.Node.html#method.row)
