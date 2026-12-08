# AFNetworking → FFCrate

Библиотека · Нужен адаптер

33 311 звёзд GitHub на 2026-12-04. [Источник показателя](https://github.com/AFNetworking/AFNetworking)

## Соответствия API

| В исходном проекте | В FFCrate |
| --- | --- |
| `AFHTTPSessionManager, AFJSONResponseSerializer` | порт HTTP и parse Result |
| `downloadTask, NSProgress, cancel` | FFCrate Transfer, staging, идентичность |

## Как перенести

Сохраните контракты NSURLSession и сериализацию ответа, пока переносите экран. Вынесите тайм-аут, повтор и ошибки в сервис, подключите ffcrate-transfer для больших загрузок.

### Менеджер сессии и сериализация

Перенесите baseURL и правила сериализации. Статусы и ошибки разделите в Rust-функции клиента.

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

Сравните ответ 200, 404 и несовместимый Content-Type.

### Cancel, progress и файлы

Сохраните прогресс отдельно от окончательного пути. Перед публикацией проверьте данные, при отмене очистите staging по своей политике.

`staged_file.rs`

```rust
use std::{fs, io, path::Path};

fn validate_and_publish(
    staged: &Path,
    destination: &Path,
    verify: impl FnOnce(&Path) -> io::Result<()>,
) -> io::Result<()> {
    verify(staged)?;
    fs::File::open(staged)?.sync_all()?;
    fs::rename(staged, destination)
}
```

**Что проверить**

Отмените загрузку при 50% и проверьте, что старый файл цел.

## Проверка результата

Сравните отмену запроса при закрытии контроллера и повторный запуск с частично скачанным файлом.

## Что поддерживается в FFCrate

Проект архивирован. При миграции логики транспорта ориентируйтесь на поддерживаемую системную обвязку.

[Документация FFCrate](/ru/api/#ffcrate-http) · [Первоисточник](https://github.com/AFNetworking/AFNetworking)
