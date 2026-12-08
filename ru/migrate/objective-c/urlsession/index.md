# URLSession → FFCrate

API и стандарты · Частичное покрытие

## Соответствия API

| В исходном проекте | В FFCrate |
| --- | --- |
| `URLSession.data(for:), URLRequest` | порт HTTP и Result |
| `background session, downloadTask, resumeData` | ffcrate-transfer, staging и журнал |

## Как перенести

Сохраните URLSession configuration, delegate и ID фоновой сессии частью Apple-хоста. Для приложения переведите потоковую докачку в ffcrate-transfer, серверные запросы оставьте выделенному адаптеру.

### Task, URLRequest и HTTP статусы

Вынесите timeout и обработку делегатов из UI. Для общих методов сохраните нативный транспорт за контрактом.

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

Сравните редирект, 304 и сетевую ошибку.

### Файлы, ETag и восстановление

Для загрузки после приостановки используйте поддерживаемый OS backend. Сохраняйте checkpoint до передачи владения, публикуйте файл после проверки.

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

Приостановите приложение и проверьте результат после его возврата.

## Проверка результата

Проверьте работу после suspension, повторную доставку delegate при перезапуске и реакцию на новый ETag.

## Что поддерживается в FFCrate

FFCrate покрывает сценарий загрузки. HTTP cookies/auth и custom session delegate сохраняются за мостом.

[Документация FFCrate](/ru/api/#ffcrate-transfer) · [Первоисточник](https://developer.apple.com/documentation/foundation/urlsession)
