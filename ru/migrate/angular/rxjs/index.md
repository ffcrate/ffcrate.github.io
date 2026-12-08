# RxJS - FFCrate

Библиотека · Нужен адаптер

31 727 звёзд GitHub на 2026-12-04. [Источник показателя](https://github.com/ReactiveX/rxjs)

## Соответствия API

| В исходном проекте | В FFCrate |
| --- | --- |
| `Observable, BehaviorSubject, unsubscribe` | `use_sync_external_store, StoreSignal` |
| `switchMap, combineLatest, debounceTime` | ID запроса, чистая функция, таймер |

## Как перенести

Перенесите поведение каждого pipe как контракт. Задайте switchMap как отмену предыдущей работы, concatMap как очередь, shareReplay как снимок с временем жизни, доставляйте события типизированно.

### Снимки и очистка подписки

Поставьте адаптер между потоком и снимком. Публикуйте только значения, которые способны менять интерфейс, и снимайте подписки с жизненным циклом.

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

Подпишитесь после первого события, проверьте начальное значение и отмену.

[Документация к примеру](/ru/libraries/hooks/#api)

### Комбинация и устаревшие ответы

Перенесите условия отмены и переключения источника. Слияние входов и фильтрация ответа должны быть отдельными функциями.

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

Подайте два запроса и один запоздалый результат.

## Проверка результата

Сравните trace при гонке ответов, отмене, backpressure и ошибке одного источника.

## Что поддерживается в FFCrate

Универсальная Observable-библиотека и планировщики RxJS в FFCrate отсутствуют.

[Документация FFCrate](/ru/libraries/worklets/) · [Первоисточник](https://rxjs.dev/guide/overview)
