# Bloc / flutter_bloc → FFCrate

Библиотека · Можно перенести

12 496 звёзд GitHub на 2026-12-04. [Источник показателя](https://github.com/felangel/bloc)

## Соответствия API

| В исходном проекте | В FFCrate |
| --- | --- |
| `Bloc, Cubit, emit` | редьюсер Scene и типы сообщения |
| `BlocBuilder, BlocListener, buildWhen` | снимок store, Scope, use_effect |

## Как перенести

Оставьте явные события и переходы по состоянию. BlocBuilder замените подпиской на снимок, BlocListener — эффектом с очисткой, repository — типизированным сервисом.

### События, состояния и emit

Сопоставьте состояния и события, сохраняя порядок их обработки. Команды записи и сетевые эффекты выделите из чистой части.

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

Прогоните ту же историю сообщений и сравните результат.

### BlocBuilder, Consumer и side effects

Экран читает снимок, действие навигации и snackbar выполните отдельной командой. Для ограничения обновлений используйте требуемую проекцию.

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

Новый снимок обновляет UI без повторной отправки старой команды.

[Документация к примеру](/ru/libraries/hooks/#api)

## Проверка результата

Сравните последовательность состояний при гонке двух событий и закрытии экрана.

## Что поддерживается в FFCrate

Очередность по типу события и debounce необходимо определить в приложении.

[Документация FFCrate](/ru/libraries/core/) · [Первоисточник](https://bloclibrary.dev/)
