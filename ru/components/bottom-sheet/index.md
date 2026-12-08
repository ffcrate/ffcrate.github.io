# Нижний лист

Откройте панель снизу с точками остановки, прокруткой содержимого и учётом клавиатуры.

Платформы — macOS, Windows, iOS, Android и веб.

[Storybook Контроль](/playground/components/bottom-sheet/) · [Встроенный пример](/playground/embed/components/bottom-sheet/)

Используемые библиотеки — ffcrate-bottom-sheet.

## JSX

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn example(_cx: &mut Scope<'_>, sheet: &ffcrate_bottom_sheet::BottomSheet<'_>, state: ffcrate_bottom_sheet::State, size: ffcrate::Size, insets: ffcrate::Edges) -> Node {
    let panel = sheet.render(
        state, size, insets, Some(sheet.close_button("Close")),
        [view! { <Text text="Period" /> }], None,
    );
    view! {
        <View class="gap-2">
            <Button key={1} action={sheet.open_action()} label="Filters" />
            {panel}
        </View>
    }
}
```

## Пример

```rust
use ffcrate::{GlobalId, Node, hooks::Scope, view};

fn bottom_sheet(cx: &mut Scope<'_>) -> Node {
    use ffcrate_bottom_sheet::{BottomSheet, Detent, State};
    let id = GlobalId::new(214_510);
    let sheet = BottomSheet::new(
        id,
        214_511,
        "Project filters",
        &[
            Detent::Points(175.0),
            Detent::Fraction(0.58),
            Detent::Fraction(0.94),
        ],
    );
    let state = State::load(cx.model(), cx.window(), id);
    let (size, insets) = super::geometry(cx.model(), cx.window());
    let panel = sheet.render(
        state,
        size,
        insets,
        Some(sheet.close_button("Close")),
        [view! { <Text text="Filter projects" /> }],
        None,
    );
    view! {
        <View gap={10.0}>
            <Button key={214_521} action={sheet.open_action()} label="Open sheet" />
            {panel}
        </View>
    }
}
```

## Методы

- `new` (`(GlobalId, u64, &str, &[Detent])`) — Идентификатор панели, диапазон действий, доступное имя и позиции.
- `render` (`(State, Size, Edges, Option<Node>, impl IntoIterator<Item = Node>, Option<Node>)`) — Собирает панель со шапкой, списком и подвалом.
- `update` (`(&mut State, &Action, Size, Edges)`) — Обрабатывает перетаскивание и возвращает типизированное событие.
- `mode` (`Mode`) — Модальный или постоянно доступный слой.
- `dismiss_on_backdrop / dismiss_on_drag / dismiss_on_escape` (`bool`) — Настраивает причины закрытия независимо.
- `sequential` (`bool`) — Ограничивает свайп соседней позицией.

### Позиции панели

Задайте точки Detent::Points или доли высоты Detent::Fraction в порядке возрастания. State хранит индекс. Выберите позицию через snap_to или перетащите ручку.

### Клавиатура и прокрутка

Панель поднимается над клавиатурой, а содержимое прокручивается между закреплёнными шапкой и подвалом. После скрытия клавиатуры панель возвращается к выбранной позиции.

### Модальный режим и события

Mode::Modal удерживает фокус внутри панели. Mode::Persistent позволяет взаимодействовать с экраном. Change::Dismissed сообщает, что закрыло панель.

[Rust API](/api/rust/ffcrate_bottom_sheet/struct.BottomSheet.html)
