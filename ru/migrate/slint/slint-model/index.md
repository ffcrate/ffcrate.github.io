# Slint Model / ModelRc — FFCrate

API и стандарты · Частичное покрытие

## Соответствия API

| В исходном проекте | В FFCrate |
| --- | --- |
| `ModelRc, VecModel, set_row_data` | снимок данных и ключ записи |
| `for model, ListView` | FlashList или VirtualRows |

## Как перенести

Замените ModelRc снимком данных, а row_changed сообщением владельцу сцены. Явно задайте ID строки и выберите FlashList или VirtualRows.

### Модель, обновления и ключи

Уведомляйте потребителей после изменения модели. Держите состояние редактирования по ключу, а не изменяемому индексу.

`use_sync_external_store.rs`

```rust
use ffcrate::{
    Node, component,
    hooks::{Scope, StoreSignal},
    view,
};
use std::cell::{Cell, RefCell};

thread_local! {
    static REVISION: Cell<u32> = const { Cell::new(0) };
    static LISTENER: RefCell<Option<StoreSignal>> = const { RefCell::new(None) };
}

// A single subscription for this example. Use a listener map for multiple mounts.
#[component]
fn status(cx: &mut Scope<'_>) -> Node {
    let revision = use_sync_external_store(
        (),
        |signal| {
            LISTENER.with_borrow_mut(|listener| *listener = Some(signal));
            Box::new(|| LISTENER.with_borrow_mut(|listener| *listener = None))
        },
        || REVISION.get(),
        || 0,
    );
    let refresh = on_press(|_| {
        REVISION.set(REVISION.get().saturating_add(1));
        LISTENER.with_borrow(|listener| {
            if let Some(signal) = listener {
                signal.notify();
            }
        });
    });
    view! { <Button action={refresh} label={format!("Revision {revision}")} /> }
}
```

**Что проверить**

Вставьте строку в начало после редактирования третьей.

[Документация к примеру](/ru/libraries/hooks/#api)

### Повторитель и виртуализация

Опишите высоту строки и метод получения видимых строк. Выбор храните отдельно от позиции.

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

Прокрутите до середины и измените состав модели.

[Документация к примеру](/ru/components/virtual-rows/)

## Проверка результата

Проверьте row insert/remove в середине, move и редактирование видимой строки после прокрутки.

## Что поддерживается в FFCrate

Точечные события Slint ModelTracker и отложенные модели переписываются вручную.

[Документация FFCrate](/ru/libraries/layout/) · [Первоисточник](https://docs.slint.dev/latest/docs/rust/slint/trait.Model)
