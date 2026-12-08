# Клиент Apollo - FFCrate

Библиотека · Частичное покрытие

19 781 звёзд GitHub на 2026-12-04. [Источник показателя](https://github.com/apollographql/apollo-client)

## Соответствия API

| В исходном проекте | В FFCrate |
| --- | --- |
| `gql, useQuery, errorPolicy` | порт GraphQL, DTO и Result |
| `InMemoryCache, typePolicies, fetchPolicy` | таблица сущностей и подписка на снимок |

## Как перенести

Сохраните GraphQL операции и контракты ошибок. Найдите typePolicies, fetchPolicy и ID объектов. Выполняйте запросы через свой транспорт и введите слой нормализации, если клиент от него зависит.

### Операции и ошибки GraphQL

Оставьте запросы и variables в API-адаптере, а тело GraphQL обрабатывайте как data и errors даже при 200. GraphQL probe проверяет связь с сервером.

`http_client.rs`

```rust
use std::{collections::BTreeMap, time::Duration};

struct Request {
    method: &'static str,
    path: String,
    headers: BTreeMap<&'static str, String>,
    body: Vec<u8>,
    timeout: Duration,
}

struct Response {
    status: u16,
    body: Vec<u8>,
}

#[derive(Debug, PartialEq, Eq)]
enum Error {
    Transport(String),
    Status(u16),
}

// Supply an OS or browser adapter with your request/response semantics.
trait Http {
    fn send(&self, request: Request) -> Result<Response, String>;
}

fn load_order(http: &dyn Http, id: u64, token: &str) -> Result<Vec<u8>, Error> {
    let response = http
        .send(Request {
            method: "GET",
            path: format!("/api/orders/{id}"),
            headers: BTreeMap::from([
                ("accept", "application/json".to_owned()),
                ("authorization", format!("Bearer {token}")),
            ]),
            body: Vec::new(),
            timeout: Duration::from_secs(8),
        })
        .map_err(Error::Transport)?;
    match response.status {
        200..=299 => Ok(response.body),
        status => Err(Error::Status(status)),
    }
}
```

**Что проверить**

Верните HTTP 200 с errors, затем частичный data. Сравните политику отображения.

### Кеш и нормализация

Сохраните стабильные идентификаторы объектов и правила слияния. Реализуйте инвалидацию кеша и подписки GraphQL в своём адаптере.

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

Обновите сущность, встречающуюся в карточке и двух списках.

[Документация к примеру](/ru/libraries/hooks/#api)

## Проверка результата

Проверьте ссылочные сущности, пагинацию, cache invalidation и ошибки GraphQL при HTTP 200.

## Что поддерживается в FFCrate

GraphQL-фича ffcrate-network проверяет доступность конечной точки. Она не предоставляет Apollo-like клиент, кеш или подписки.

[Документация FFCrate](/ru/api/#ffcrate-network) · [Первоисточник](https://www.apollographql.com/docs/react/caching/overview)
