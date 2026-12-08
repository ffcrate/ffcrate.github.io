# Обновление / OkHttp → FFCrate

Библиотека · Нужен адаптер

43 945 звёзд GitHub · Retrofit на 2026-12-04. [Источник показателя](https://github.com/lysine-dev/retrofit)

## Соответствия API

| В исходном проекте | В FFCrate |
| --- | --- |
| `@GET, @Path, Converter, OkHttp Interceptor` | порт HTTP, DTO и общие заголовки |
| `Call.cancel, enqueue, retryOnConnectionFailure` | адаптер отмены и ID запуска |

## Как перенести

Сохраните аннотированные контракты методов, nullable поля, сериализацию и коды ошибок. Переведите вызовы за Rust-интерфейс репозитория и оставьте транспорт настроенному хосту, пока API не реализованы.

### Сигнатуры, конвертеры и interceptors

Вынесите параметры пути, тип ответа и набор заголовков в Rust-функцию. Конвертеры обработки тела оставьте на границе.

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

Сравните bind параметра, статус и ошибку декодирования.

### Отмена, повтор и ошибка Call

Не изменяйте поведение мутаций при таймауте. Активный ключ отменяйте, а получившийся поздний ответ проверяйте повторно.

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

Сымитируйте timeout с повтором GET и отменой до ответа.

## Проверка результата

Сравните вызов с auth, refresh токена, multipart, response timeout и отмену при навигации.

## Что поддерживается в FFCrate

Полный Retrofit-like HTTP API и интерцепторы пока не входят в ffcrate-http.

[Документация FFCrate](/ru/api/#ffcrate-http) · [Первоисточник](https://github.com/square/retrofit)
