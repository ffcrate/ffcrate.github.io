# Клиент Ktor - FFCrate

Библиотека · Нужен адаптер

14 587 звёзд GitHub · Ktor на 2026-12-04. [Источник показателя](https://github.com/ktorio/ktor)

## Соответствия API

| В исходном проекте | В FFCrate |
| --- | --- |
| `HttpClient, defaultRequest, ContentNegotiation` | порт HTTP и кодек DTO |
| `HttpRequestRetry, suspend, cancel` | ID запроса, обработка retry и отмена |

## Как перенести

Сохраните request/response contract, engine, ContentNegotiation, auth и cancellation. Для файлов используйте ffcrate-transfer. Для API портируйте сетевой адаптер по контракту или пока оставьте Ktor за границей KMP.

### HttpClient и плагины

Задайте логику Content-Type, headers и таймаута у адаптера. Клиентский кодек запросов и ответов перенесите отдельно.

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

Проверьте невалидный JSON, 403 и установленный header.

### Coroutines, retry и очередь

Сохраните правила повтора по методу и причине отказа, особенно для записи. Устаревший ответ не должен заменять вид.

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

Повторите timeout и проверьте отсутствие двойной мутации.

## Проверка результата

Проверьте типизированный телеответ, CORS, cookies, retry после 401 и тайм-аут.

## Что поддерживается в FFCrate

Общего эквивалента plugin pipeline и WebSocket API в ffcrate-http нет.

[Документация FFCrate](/ru/api/#ffcrate-http) · [Первоисточник](https://ktor.io/docs/client-create-new-application.html)
