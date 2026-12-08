# StickySidebar

Удерживайте боковую панель у края видимой области при прокрутке содержимого.

Платформы — macOS, Windows и веб.

[Storybook Контроль](/playground/components/sticky-sidebar/) · [Встроенный пример](/playground/embed/components/sticky-sidebar/)

## JSX

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>, filters: Node, results: Node) -> Node {
    view! {
        <Row class="gap-4">
            <StickySidebar key={cx.action("filters")} width={180.0} spacing={(12.0, 12.0)}>
                {filters}
            </StickySidebar>
            <View class="flex-1">{results}</View>
        </Row>
    }
}
```

## Пример

```rust
use ffcrate::{Node, hooks::Scope, view};

fn sticky_sidebar(cx: &mut Scope<'_>) -> Node {
    let count = knob(cx, "sticky-sidebar", "rows")
        .parse::<u16>()
        .unwrap_or(18);
    let height = knob(cx, "sticky-sidebar", "height")
        .parse::<f32>()
        .unwrap_or(210.0);
    let filters: Vec<_> = (1..=9)
        .map(|i| view! { <Text text={format!("Filter {i}")} height={20.0}/> })
        .collect();
    let results: Vec<_> = (1..=count)
        .map(|i| view! { <Text text={format!("Entry {i}")} height={28.0}/> })
        .collect();
    view! {
        <ScrollView key={11} height={height}>
            <Row gap={10.0}>
                <StickySidebar key={12} spacing={(6.0, 6.0)} width={103.0}>
                    <View class="p-2 bg-control" gap={6.0}>{filters}</View>
                </StickySidebar>
                <View class="flex-1 gap-2">{results}</View>
            </Row>
        </ScrollView>
    }
}
```

## Методы

- `new` (`(u64, impl Into<Node>)`) — Стабильный ненулевой ключ и произвольное содержимое панели.
- `spacing` (`(f32, f32)`) — Отступы от верхнего и нижнего краёв видимой области прокрутки.
- `Node::width` (`f32`) — Ширина панели после преобразования в Node.

### Общий скролл с результатами

Прокрутите журнал вниз до нижних фильтров. При развороте панель сразу движется вместе с журналом, пока её верх не закрепится. В конце журнала граница секции уводит панель вместе с собой.

### Короткая и длинная панель

Включите компактные фильтры, чтобы сравнить поведение. Поместите боковую панель в растянутую ячейку Row или Grid с результатами. Высота ячейки задаёт предел перемещения.

[Rust API](/api/rust/ffcrate/struct.StickySidebar.html)
