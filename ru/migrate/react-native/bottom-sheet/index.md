# Горхомский нижний лист FFCrate

Библиотека · Частичное покрытие

9 113 звёзд GitHub на 2026-12-04. [Источник показателя](https://github.com/gorhom/react-native-bottom-sheet)

## Соответствия API

| В исходном проекте | В FFCrate |
| --- | --- |
| `BottomSheet, snapPoints, enableDynamicSizing` | BottomSheet, слой, измерение контента |
| `BottomSheetTextInput, BottomSheetScrollView` | `KeyboardStickyView, GestureDetector` |

## Как перенести

Перенесите snap points, modal backdrop и scroll container в ffcrate-bottom-sheet или Dialog для простого сценария. Явно задайте drag ownership и поведение с клавиатурой.

### Встроенный слой и snap points

Опишите разрешённые позиции, максимальный размер и размещение за safe area. Открытие храните в модели главного экрана.

`bottom_sheet.rs`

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

**Что проверить**

Проверьте короткий и длинный контент в обеих ориентациях.

[Документация к примеру](/ru/components/bottom-sheet/)

### Клавиатура и вложенная прокрутка

Определите приоритет вертикального скролла и drag листа и одного владельца подъёма клавиатуры.

`keyboard.rs`

```rust
use ffcrate::{KeyboardChatScrollView, KeyboardStickyView, Node, view};

fn conversation(messages: impl IntoIterator<Item = Node>, draft: &str) -> Node {
    KeyboardChatScrollView::new(701, messages)
        .gap(6.0)
        .with_composer(KeyboardStickyView::new(
            view! { <Field key={702} action={703} label="Message" value={draft} /> },
        ))
        .into()
}
```

**Что проверить**

Медленно тяните список и затем переместите панель при открытой клавиатуре.

## Проверка результата

Проверьте swipe, snap после быстрого движения, keyboard resize, dismiss и back на iOS и Android.

## Что поддерживается в FFCrate

Сложные взаимодействия с nested gestures и нестандартными snap points проверьте отдельно.

[Документация FFCrate](/ru/api/#ffcrate-bottom-sheet) · [Первоисточник](https://gorhom.dev/react-native-bottom-sheet/)
