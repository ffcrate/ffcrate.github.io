# FlutterFire/Firebase — FFCrate

SDK · Нужен адаптер

9 282 звёзд GitHub на 2026-12-04. [Источник показателя](https://github.com/firebase/flutterfire)

## Соответствия API

| В исходном проекте | В FFCrate |
| --- | --- |
| `FirebaseAuth, authStateChanges` | порт авторизации и внешний снимок |
| `FirebaseFirestore, FirebaseStorage, rules` | сохранённый backend или адаптер сервиса |

## Как перенести

Разделите Firebase Auth, Firestore, Storage, Analytics и Messaging. Сохраните Cloud contracts за сервисами и адаптерами. Переносите каждый подсервис и данные независимо.

### Сессия входа и обновление

Сохраните провайдер и договор о check/refresh. Перенос UI не меняет авторизацию сервиса.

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

Проверьте истекший токен и обновление двух наблюдателей.

[Документация к примеру](/ru/libraries/hooks/#api)

### Firestore, Storage и backend

Запросы к сервису перенесите в узкий порт. Offline rules, транзакции, SDK-события и защиту данных сохраните как отдельные тестируемые требования.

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

Проверьте отказ чтения, конфликт записи и разброс latency.

## Проверка результата

Проверьте токен после рестарта, подписки в фоне, разрешения push и правила безопасности на тестовом проекте.

## Что поддерживается в FFCrate

Выделенного SDK Firebase в FFCrate нет. Поддержка конкретной службы зависит от её официального интерфейса.

[Документация FFCrate](/ru/api/#ffcrate-auth-session) · [Первоисточник](https://firebase.google.com/docs/flutter/setup)
