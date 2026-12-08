# AndroidX Paging — FFCrate

Библиотека · Частичное покрытие

## Соответствия API

| В исходном проекте | В FFCrate |
| --- | --- |
| `PagingSource, Flow<PagingData>, LoadState` | ключ запроса, pending и Result |
| `LazyPagingItems, itemKey, placeholders` | VirtualRows, ключ записи, skeleton |

## Как перенести

Отделите PagingSource key и RemoteMediator от списка. Публикуйте состояние страниц, ошибки и стабильные ID в сцену, показывайте загруженные строки FlashList.

### Ключ страницы и LoadState

Сохраните remoteKey, размер страницы и раздельные ошибки refresh/append. Дедуплицируйте пересекающиеся страницы по ID записи.

`query_result.rs`

```rust
#[derive(Default)]
struct Query<T> {
    active: u64,
    result: Option<Result<T, String>>,
}

impl<T> Query<T> {
    fn start(&mut self) -> u64 {
        self.active += 1;
        self.active
    }

    fn finish(&mut self, ticket: u64, result: Result<T, String>) -> bool {
        if self.active != ticket {
            return false;
        }
        self.result = Some(result);
        true
    }
}
```

**Что проверить**

Добавьте страницу с дубликатом и повторите after-error.

### Lazy items и якорь

Отдельно моделируйте placeholder и закоммиченные записи. Сохраняйте якорь по ID, когда prepend меняет индексы.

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

Испытайте prepend над скроллом при медленной загрузке.

[Документация к примеру](/ru/components/virtual-rows/)

## Проверка результата

Воспроизведите refresh после reconnect, prepend от предыдущего ключа и повтор после failed append.

## Что поддерживается в FFCrate

Виртуализация есть. Paging orchestration, межзапросная отмена и запись в локальную базу остаются прикладными.

[Документация FFCrate](/ru/libraries/layout/) · [Первоисточник](https://developer.android.com/topic/libraries/architecture/paging/v3-overview)
