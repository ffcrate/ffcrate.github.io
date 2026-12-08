# Redux Toolkit / RTK Query → FFCrate

Библиотека · Частичное покрытие

11 249 звёзд GitHub на 2026-12-04. [Источник показателя](https://github.com/reduxjs/redux-toolkit)

## Соответствия API

| В исходном проекте | В FFCrate |
| --- | --- |
| `createSlice, createReducer, dispatch` | enum Message, чистый reduce |
| `Provider, useSelector, createApi` | Context, use_memo, порт данных |

## Как перенести

Представьте действия и их данные перечислениями Rust, а редьюсеры — функциями. Сохраните селекторы и порядок middleware. Для RTK Query отдельно перенесите инвалидацию по тегам и откат изменений.

### Slice, actions и редьюсер

Сохраните семантику действий. Immer-патчи замените изменением Rust-полей внутри редьюсера или копией состояния.

`typed_state.rs`

```rust
#[derive(Clone, Debug, Default, PartialEq, Eq)]
struct Orders {
    selected: Option<u64>,
}

enum Message {
    Select(u64),
    Leave,
}

fn reduce(state: &mut Orders, message: Message) {
    state.selected = match message {
        Message::Select(id) => Some(id),
        Message::Leave => None,
    };
}
```

**Что проверить**

Воспроизведите Select и Leave на одинаковых входах.

### Provider, селекторы и RTK Query

Снимок источника становится входом селекторов. Refetch, cache tags и middleware RTK Query разберите отдельно в адаптере данных.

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

Отправьте действие и проверьте актуальные селекторы, повторный запрос и отмену при уходе.

[Документация к примеру](/ru/libraries/hooks/#api)

## Проверка результата

Воспроизведите записанную последовательность действий и результат оптимистичной мутации при отказе сервера.

## Что поддерживается в FFCrate

FFCrate даёт модель и подписки, middleware Redux и нормализованный серверный кеш реализуются приложением.

[Документация FFCrate](/ru/libraries/hooks/) · [Первоисточник](https://redux.js.org/toolkit/rtk-query/overview)
