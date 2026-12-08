# UIKit - FFCrate

SDK · Нужен адаптер

## Соответствия API

| В исходном проекте | В FFCrate |
| --- | --- |
| `UIViewController, UITableView, UIStackView` | `Scene, View, FlashList` |
| `addChild, delegate, safeAreaInsets` | Embedded, viewport, сообщения |

## Как перенести

Выберите экран под одним UIViewController. Сохраните родительскую навигацию, менеджер клавиатуры и права. Поверхность FFCrate подключите через Embedded и реализацию Canvas, делегатам назначьте события.

### UIViewController и список

Снимите ответственность контроллера за данные и ввод. Перенесите таблицу по стабильным сегментам и высоте строк.

`flash_list.rs`

```rust
use ffcrate::{FlashItem, Node, hooks::Scope, view};

fn flash_list(_cx: &mut Scope<'_>) -> Node {
    let items = (1..=50).map(|i| FlashItem::new(i, format!("Project {i:02}"), "Design"));
    view! { <FlashList key={13} height={160.0} row_height={38.0} overscan={2} items={items}/> }
}
```

**Что проверить**

Откройте список со смешанными высотами, смените Dynamic Type.

[Документация к примеру](/ru/components/flash-list/)

### Встраивание, делегат и safe area

Сохраните UIKit родителем сцены. Передавайте safe area и размеры один раз, а обратные действия — через известный протокол.

`host_command.rs`

```rust
enum Command {
    OpenOrder(u64),
    Cancel,
}

fn decode(name: &str, payload: &str) -> Option<Command> {
    match name {
        "open-order" => Some(Command::OpenOrder(payload.parse().ok()?)),
        "cancel" if payload.is_empty() => Some(Command::Cancel),
        _ => None,
    }
}
```

**Что проверить**

Проверьте поворот, клавиатуру и закрытие контейнера.

## Проверка результата

Сравните lifecycle при dismiss, sheet, rotation и task switch, VoiceOver и native gestures.

## Что поддерживается в FFCrate

Готового автоматического UIViewController wrapper для любого проекта нет. Интеграцию API UIKit сохраняет адаптер приложения.

[Документация FFCrate](/ru/api/#ffcrate-brownfield) · [Первоисточник](https://developer.apple.com/documentation/uikit)
