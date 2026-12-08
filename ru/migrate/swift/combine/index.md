# Комбинация FFCrate

SDK · Нужен адаптер

## Соответствия API

| В исходном проекте | В FFCrate |
| --- | --- |
| `Publisher, sink, AnyCancellable` | внешний снимок и cleanup |
| `switchToLatest, debounce, receive(on:)` | ID операции и команды хоста |

## Как перенести

Снимите граф Publisher/Subscriber, Scheduler и AnyCancellable. Преобразуйте нужный выход в сообщения или store snapshot, отменяйте подписку у владельца, сохраняйте ошибку и семантику backpressure.

### Publisher, sink и cancellation

Поддержите lifecycle подписки и тип ошибки. При частых публикациях определите, какие снимки нужны UI.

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

Снимите экран и убедитесь, что после закрытия не приходят изменения.

[Документация к примеру](/ru/libraries/hooks/#api)

### Операторы и смена потока

Явно представьте смену активного источника и очередь доставки. Владелец UI применяет только нужный ответ.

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

После смены подписки доставьте запоздалый результат.

## Проверка результата

Воспроизведите delayed delivery, cancel и завершение failed publisher, который выдаёт ответ после закрытия сцены.

## Что поддерживается в FFCrate

Combine сохраняется в Swift-обвязке или переписывается по контракту.

[Документация FFCrate](/ru/libraries/worklets/) · [Первоисточник](https://developer.apple.com/documentation/combine)
