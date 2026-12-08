# FlashList

Отрисовывайте видимую часть длинного списка из элементов FlashItem с ключами.

Платформы — macOS, Windows и веб.

[Storybook Контроль](/playground/components/flash-list/) · [Встроенный пример](/playground/embed/components/flash-list/)

## JSX

```rust
use ffcrate::{FlashItem, Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>, records: Vec<FlashItem>) -> Node {
    let key = cx.action("lines");
    view! { <FlashList key={key} height={210.0} row_height={38.0} items={records}/> }
}
```

## Пример

```rust
use ffcrate::{FlashItem, Node, hooks::Scope, view};

fn flash_list(_cx: &mut Scope<'_>) -> Node {
    let items = (1..=50).map(|i| FlashItem::new(i, format!("Project {i:02}"), "Design"));
    view! { <FlashList key={13} height={160.0} row_height={38.0} overscan={2} items={items}/> }
}
```

## Методы

- `items` (`Iterable<FlashItem>`) — Записи в порядке отображения.
- `row_height / overscan` (`f32 / usize`) — Одинаковая высота строк и число запасных строк.
- `action` (`u64`) — Действие ItemPress для нажатой записи.

### Данные вместо дерева строк

Каждой записи передайте `FlashItem` с постоянным ID, названием и второй строкой. Для теста производительности можно создать нумерованный источник через `numbered`.

### Действия и производительность

Рендерер раскладывает видимое окно и несколько запасных строк. При нажатии читайте `Action::item`, чтобы определить запись после сортировки или фильтрации.

[Rust API](/api/rust/ffcrate/struct.Node.html#method.flash_list)
