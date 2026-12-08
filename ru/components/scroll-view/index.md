# ScrollView

Прокручивайте группу элементов и сохраняйте позицию, пока контейнер смонтирован.

Платформы — macOS, Windows и веб.

[Storybook Контроль](/playground/components/scroll-view/) · [Встроенный пример](/playground/embed/components/scroll-view/)

## JSX

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>, entries: Vec<Node>) -> Node {
    let list = cx.action("entries");
    view! { <ScrollView key={list} height={220.0}>{entries}</ScrollView> }
}
```

## Пример

```rust
use ffcrate::{Node, hooks::Scope, view};

fn scroll_view(_cx: &mut Scope<'_>) -> Node {
    let rows: Vec<_> = (1..=60)
        .map(|i| view! { <Text text={format!("Entry {i:02}")} height={25.0}/> })
        .collect();
    view! {
        <ScrollView class="p-2 bg-surface" key={10} height={159.0} gap={7.0}>
            {rows}
        </ScrollView>
    }
}
```

## Методы

- `key` (`u64`) — Идентификатор прокручиваемой области.
- `height / flex` (`f32`) — Ограничивает размер окна прокрутки.
- `on_scroll_end` (`u64`) — Действие ScrollEnd в нативном рендерере. Может прийти при первой отрисовке, если весь контент помещается.

### Размер области

Задайте `height` или выделите `flex(1.0)` в контейнере с ограниченной высотой. Строки могут иметь разную высоту и любые интерактивные дочерние узлы.

### Прокрутка и повторный рендер

Используйте стабильный `key`, чтобы позиция прокрутки переживала обновление сцены. Для сотен однотипных строк фиксированной высоты используйте FlashList или VirtualRows.

### Инерция на сенсорном экране

В профилях iOS и Android потяните список внутри превью и быстро отпустите. iOS оттягивает содержимое за край и плавно возвращает его. Профиль Android 12+ растягивает содержимое у границы. Повторное касание останавливает движение.

[Rust API](/api/rust/ffcrate/struct.Node.html#method.scroll_view)
