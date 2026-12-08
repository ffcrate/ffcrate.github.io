# VirtualRows

Отрисовывайте видимый диапазон списка с одинаковой высотой строк и своим представлением строки.

Платформы — macOS, Windows и веб.

[Storybook Контроль](/playground/components/virtual-rows/) · [Встроенный пример](/playground/embed/components/virtual-rows/)

## JSX

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>, rows: Vec<Node>) -> Node {
    let key = cx.action("rows");
    view! { <VirtualRows key={key} row_height={42.0} overscan={4}>{rows}</VirtualRows> }
}
```

## Пример

```rust
use ffcrate::{Node, hooks::Scope, view};

fn virtual_rows(_cx: &mut Scope<'_>) -> Node {
    let rows: Vec<_> = (1..=40)
        .map(|i| {
            view! {
                <Row padding={6.0} gap={14.0}>
                    <Text text={format!("Entry {i:02}")}/>
                    <Text text={format!("{} items", 300 + i * 8)}/>
                </Row>
            }
        })
        .collect();
    view! { <VirtualRows key={14} height={161.0} row_height={32.0} overscan={3}>{rows}</VirtualRows> }
}
```

## Методы

- `row_height` (`f32`) — Фиксированный размер строки вдоль оси прокрутки.
- `overscan` (`usize`) — Запас строк перед и после видимой области.
- `children` (`Iterable<Node>`) — Разметка каждой строки.

### Собственное содержимое строк

Передайте через `children` компактные карточки, ячейки или кнопки. Задайте `row_height` с учётом самого высокого содержимого, чтобы соседние строки сохраняли одинаковый шаг.

### Граница виртуализации

Сцена передаёт дерево всех строк. Раскладка и отрисовка выполняются для видимых строк и запаса. Ключи интерактивных узлов выводите из ID записи.

[Rust API](/api/rust/ffcrate/struct.Node.html#method.virtual_rows)
