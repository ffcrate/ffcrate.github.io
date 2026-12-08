# Alamofire — FFCrate

Библиотека · Нужен адаптер

42 396 звёзд GitHub на 2026-12-04. [Источник показателя](https://github.com/Alamofire/Alamofire)

## Соответствия API

| В исходном проекте | В FFCrate |
| --- | --- |
| `AF.request, validate, responseDecodable` | порт HTTP и проверка статуса |
| `RequestInterceptor, RetryPolicy, cancel` | явная политика повтора и ID |

## Как перенести

Перенесите request builders, response validation, retry и адаптер токена за интерфейс HTTP-сервиса. Для проверяемых скачиваний используйте ffcrate-transfer, привязав отмену к владельцу.

### Запросы, валидация и декодирование

Определите способ кодирования параметров, заголовки, JSON DTO и поведение статуса. Для сохранённого Apple-транспорта сделайте узкий адаптер.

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

Проверьте 201, 401 и битое тело.

### Interceptor, adapter и отмена

Отделите авторизацию от retry. Отмена request и защита модели от запоздалого события проверяются раздельно.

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

Откройте другой заказ в момент обновления токена.

## Проверка результата

Проверьте коды 401/429, две параллельные операции refresh, прогресс и устаревшие callbacks.

## Что поддерживается в FFCrate

Запросы с перехватчиками и сериализацией остаются API приложения или Apple-обвязки.

[Документация FFCrate](/ru/api/#ffcrate-http) · [Первоисточник](https://alamofire.github.io/Alamofire/)
