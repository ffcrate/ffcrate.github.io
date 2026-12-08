# Исполнитель: FFCrate

Библиотека · Нужен адаптер

12 844 звёзд GitHub на 2026-12-04. [Источник показателя](https://github.com/cfug/dio)

## Соответствия API

| В исходном проекте | В FFCrate |
| --- | --- |
| `Dio, BaseOptions, Interceptors` | порт HTTP и Rust middleware-политика |
| `CancelToken, onReceiveProgress` | отмена транспорта, ID и события прогресса |

## Как перенести

Сохраните политики авторизации, timeout, retry, interceptors и отмену за общим HttpClient приложения. Для больших файлов используйте ffcrate-transfer с проверкой SHA-256.

### BaseOptions, headers и interceptors

Вынесите базовый URL и auth header в клиентский адаптер, обработку статуса — в Result. Поддержку метода и заголовков подтвердите для каждого хоста.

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

Сравните 2xx, timeout и 401 с фикстурным транспортом.

### CancelToken и прогресс

Отмените IO, где это возможно. Модель отдельно проверяет ID, чтобы поздний ответ не обновил другой заказ.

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

Остановите загрузку при уходе и доставьте запоздавший ответ.

## Проверка результата

Прогоните refresh токена ровно один раз, тайм-аут, повтор запроса, смену сети и отмену передачи.

## Что поддерживается в FFCrate

Текущий ffcrate-http ориентирован на HTTPS-загрузки и ограниченные пробы. Полного HTTP API с interceptor pipeline здесь нет.

[Документация FFCrate](/ru/api/#ffcrate-http) · [Первоисточник](https://pub.dev/packages/dio)
