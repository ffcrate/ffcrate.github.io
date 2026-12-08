# SWR → FFCrate

Библиотека · Частичное покрытие

32 492 звёзд GitHub на 2026-12-04. [Источник показателя](https://github.com/vercel/swr)

## Соответствия API

| В исходном проекте | В FFCrate |
| --- | --- |
| `useSWR, key, fetcher` | ID запроса и выбранный источник |
| `fallbackData, mutate, revalidateOnFocus` | снимок источника, порт данных и реактивация |

## Как перенести

Вынесите cache key и fetcher, отметьте revalidation on focus/reconnect и mutate. Отдавайте hook снимок с TTL и текущим error. При оптимизме храните предыдущее значение.

### Ключ и запоздалый результат

Выключенный ключ моделируйте отсутствием команды. Сохраните дедупликацию и фильтрацию ответа по текущему идентификатору.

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

Переключите ключ до завершения и проверьте последнюю запись.

### Revalidate, mutate и initialData

Кеш, свежесть и реакция на фокус — отдельные решения. Соберите первый снимок SSR из того же fallbackData.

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

Мутация и последующий фокус не возвращают старое значение.

[Документация к примеру](/ru/libraries/hooks/#api)

## Проверка результата

Сравните вызовы двух подписчиков, возвращение вкладки, offline error и optimistic rollback.

## Что поддерживается в FFCrate

Автоматическое распределение кеша SWR и mutate не входят в FFCrate.

[Документация FFCrate](/ru/libraries/hooks/) · [Первоисточник](https://swr.vercel.app/docs/getting-started)
