# TanStack Query — FFCrate

Библиотека · Частичное покрытие

50 805 звёзд GitHub на 2026-12-04. [Источник показателя](https://github.com/TanStack/query)

## Соответствия API

| В исходном проекте | В FFCrate |
| --- | --- |
| `queryKey, queryFn, enabled` | типизированный ключ и ID запроса |
| `staleTime, gcTime, initialData` | кеш с бюджетом и политика свежести |
| `useMutation, onMutate, invalidateQueries` | действия, снимок отката, адресный refresh |
| `QueryClientProvider, HydrationBoundary` | StoreSignal, подписка, серверный снимок |

## Как перенести

Сохраните ключи запросов и правила устаревания данных. Задайте отдельные состояния для ожидания и ошибки. Определите, какие изменения можно отложить без сети.

### Ключ и выполнение запроса

Представление получает состояние активного заказа: ожидание, ошибку или результат. Ключ запроса, актуальность и отмену хранит вызывающий код.

```tsx
import type { UseQueryResult } from "@tanstack/react-query";

export function Order({ result }: { result: UseQueryResult<{ title: string }> }) {
  if (result.isPending) return <p>Loading order…</p>;
  if (result.isError) return <p>{result.error.message}</p>;
  return <h1>{result.data.title}</h1>;
}
```

`order_result.rs`

```rust
use ffcrate::{Node, view};

fn order(result: Option<Result<&str, &str>>) -> Node {
    match result {
        None => view! { <Text text="Loading order…"/> },
        Some(Err(message)) => view! { <Text text={message}/> },
        Some(Ok(title)) => view! { <Heading level={1} text={title}/> },
    }
}
```

**Что проверить**

Передайте обеим версиям ожидание, ошибку и результат. Сравните текст в каждом состоянии.

### Кеш, staleTime и GC

Задайте TTL и время хранения отдельно. MemoryCache ограничивает память. Timestamps, фоновое обновление и дедупликацию реализуйте вокруг него.

`memory_cache.rs`

```rust
#[cfg(feature = "cache")]
use ffcrate::cache::{Limits, MemoryCache};

#[cfg(feature = "cache")]
fn thumbnail(
    cache: &mut MemoryCache<Vec<u8>>,
    key: &str,
    load: impl FnOnce() -> Vec<u8>,
) -> Vec<u8> {
    if let Some(bytes) = cache.get(key) {
        return bytes.clone();
    }
    let bytes = load();
    let _ = cache.insert(key.to_owned(), bytes.clone(), bytes.len() as u64);
    bytes
}

#[cfg(feature = "cache")]
fn thumbnails() -> MemoryCache<Vec<u8>> {
    MemoryCache::new(Limits {
        max_total_bytes: Some(32 * 1024 * 1024),
        ..Limits::default()
    })
}
```

**Что проверить**

Смоделируйте свежую запись, протухание и вытеснение по лимиту.

### Мутации и инвалидация

Опишите optimistic patch, его обратное действие и затронутые ключи. Для параллельных изменений используйте последовательность или idempotency на сервере.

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

Верните 409 во время optimistic update и сравните восстановление списка.

### Подписка и первый снимок

Подключите вид к одному снимку на ключ, а сервер заранее заполняет только безопасные данные. Для refresh при возврате используйте событие хоста.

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

SSR и первый клиентский результат совпадают, подписка удаляется при уходе.

[Документация к примеру](/ru/libraries/hooks/#api)

## Проверка результата

Откройте два компонента с одним запросом. Проверьте переиспользование, отмену и повторную подписку. Отключите сеть при записи и проверьте повтор или откат.

## Что поддерживается в FFCrate

FFCrate даёт кеш ресурсов и состояние сети. Объединение одинаковых запросов, инвалидацию, повторы и откат оптимистичных изменений реализует приложение.

[Документация FFCrate](/ru/api/#ffcrate-cache) · [Первоисточник](https://tanstack.com/query/latest/docs/framework/react/overview)
