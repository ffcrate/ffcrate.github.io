# Виртуальный TanStack FFCrate

Библиотека · Частичное покрытие

7 226 звёзд GitHub на 2026-12-04. [Источник показателя](https://github.com/TanStack/virtual)

## Соответствия API

| В исходном проекте | В FFCrate |
| --- | --- |
| `useVirtualizer, estimateSize, measureElement` | VirtualRows, размер строки и viewport |
| `scrollToIndex, getItemKey, scrollOffset` | FlashList, ключ и смещение |

## Как перенести

Перенесите стабильные ключи строк, overscan и позицию якоря. Для одинаковой высоты используйте VirtualRows, для простых списков начните с FlashList.

### Виртуальное окно и измерение

Сохраните overscan и оценку размера там, где они влияют на UX. У переменной высоты подтвердите замеры после смены размера окна.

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

Сравните быстрый скролл списка переменной высоты.

[Документация к примеру](/ru/components/virtual-rows/)

### Якорь и программная прокрутка

Свяжите индекс с текущей выборкой. При вставке сверху восстановите положение по ID и относительному смещению.

`flash_list.rs`

```rust
use ffcrate::{FlashItem, Node, hooks::Scope, view};

fn flash_list(_cx: &mut Scope<'_>) -> Node {
    let items = (1..=50).map(|i| FlashItem::new(i, format!("Project {i:02}"), "Design"));
    view! { <FlashList key={13} height={160.0} row_height={38.0} overscan={2} items={items}/> }
}
```

**Что проверить**

Отфильтруйте половину списка, вернитесь к прежней записи.

[Документация к примеру](/ru/components/flash-list/)

## Проверка результата

Вставьте строки выше видимой области и измерьте скачок прокрутки. Повторите с несколькими высотами строк.

## Что поддерживается в FFCrate

Если исходный виртуализатор измеряет произвольные элементы, перенесите правила измерения и компенсации смещения отдельно.

[Документация FFCrate](/ru/libraries/layout/) · [Первоисточник](https://tanstack.com/virtual/latest)
