# FlashList - FFCrate

Библиотека · Можно перенести

7 260 звёзд GitHub на 2026-12-04. [Источник показателя](https://github.com/Shopify/flash-list)

## Соответствия API

| В исходном проекте | В FFCrate |
| --- | --- |
| `FlashList, renderItem, keyExtractor` | FlashList::new и ключи из данных |
| `getItemType, estimated sizes, maintainVisibleContentPosition` | VirtualRows, измерение и восстановление якоря |

## Как перенести

Перенесите item IDs, типы строк и estimated size. Начните с FlashList, при необходимости переменной измеряемой высоты проверьте VirtualRows, а модель редактирования держите по ключу строки.

### Данные, ключ и тип строки

Сохраните ID и способ измерения рядов, визуальные состояния держите по записи. Различный тип Item оформите отдельной функцией.

`flash_list.rs`

```rust
use ffcrate::{FlashItem, Node, hooks::Scope, view};

fn flash_list(_cx: &mut Scope<'_>) -> Node {
    let items = (1..=50).map(|i| FlashItem::new(i, format!("Project {i:02}"), "Design"));
    view! { <FlashList key={13} height={160.0} row_height={38.0} overscan={2} items={items}/> }
}
```

**Что проверить**

Прокрутите смешанные записи, затем переставьте содержимое.

[Документация к примеру](/ru/components/flash-list/)

### Высота и якорь списка

Если высоты различаются, сравните измеренный вариант. Вставки сверху обрабатывайте по ключу видимой записи и offset.

`virtual_rows.rs`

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

**Что проверить**

Вставьте запись над текущей, сравните прокрутку до и после.

[Документация к примеру](/ru/components/virtual-rows/)

## Проверка результата

Измерьте длинный список и скорость заполнения после быстрого fling, сохраните позицию при вставке/удалении строки сверху.

## Что поддерживается в FFCrate

Слоты и алгоритм переработки React-элементов FlashList не переносятся.

[Документация FFCrate](/ru/components/flash-list/) · [Первоисточник](https://shopify.github.io/flash-list/)
