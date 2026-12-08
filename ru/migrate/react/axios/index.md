# Axios → FFCrate

Библиотека · Нужен адаптер

109 527 звёзд GitHub на 2026-12-04. [Источник показателя](https://github.com/axios/axios)

## Соответствия API

| В исходном проекте | В FFCrate |
| --- | --- |
| `axios.create, baseURL, params, timeout` | порт Http, Request, Response |
| `axios.get<T>, AxiosError, validateStatus` | Result<Dto, Error> и явная проверка статуса |
| `interceptors.request/response, refresh` | адаптер Http и типизированный сервис |
| `AbortController, signal, CancelToken` | отмена transport + ID запроса |
| `onDownloadProgress, responseType: blob` | ffcrate-transfer, staging и проверка целостности |

## Как перенести

Сохраните base URL, defaults, cancellation и response adapters. Разделите браузерный HTTP и загрузку файлов, определите DTO и политику ошибок отдельно от сцены.

### Экземпляр, URL и заголовки

Перенесите настройки экземпляра в адаптер. Запишите правила сериализации query и базового URL. ffcrate-http предоставляет системную загрузку и range, произвольный API требует транспортного адаптера.

**Исходная интеграция**

```typescript
import axios from "axios";

const api = axios.create({
  baseURL: "https://orders.example/api",
  timeout: 8000,
  headers: { Accept: "application/json" },
});

export async function loadOrder(id: number, token: string, signal?: AbortSignal) {
  const { data } = await api.get<{ id: number; title: string }>("/orders/" + id, {
    headers: { Authorization: "Bearer " + token }, signal,
  });
  return data;
}
```

**API FFCrate для переноса**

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

Подайте URL с Unicode и пробелом, сравните сериализацию на клиенте и тестовом сервере.

### HTTP статусы и декодирование

Проверьте договор validateStatus, предоставьте DTO после декодирования bytes. Различайте отказ транспорта и HTTP-статус.

**Что проверить**

Ожидайте отдельные результаты для 200, 404, 422, timeout и битого JSON.

### Интерцепторы, auth и повтор

Поставьте подготовку заголовков до send, обработку 401 после. Обновление токена делайте на одно активное обновление с ограниченным повтором.

`services.rs`

```rust
use ffcrate::{Node, hooks::Scope, view};
use std::rc::Rc;

struct WorkspaceName(&'static str);

fn workspace(cx: &mut Scope<'_>) -> Node {
    let label = cx
        .use_service::<WorkspaceName>()
        .map_or("Personal", |name| name.0);
    view! { <Text text={label} /> }
}

fn project(cx: &mut Scope<'_>) -> Node {
    cx.provide_services(
        |services| services.insert(Rc::new(WorkspaceName("Design"))),
        |cx| cx.child("workspace", workspace),
    )
}
```

**Что проверить**

Доставьте два ответа 401 одновременно и проверьте один refresh.

[Документация к примеру](/ru/libraries/hooks/#api)

### Отмена и устаревшие ответы

Передавайте поддерживаемый сигнал отмены в транспорт. При возвращении ответа обновляйте модель только для активного ID, включая ветвь ошибки.

**Исходная интеграция**

```typescript
let current: AbortController | undefined;

export async function openOrder(id: number, token: string) {
  current?.abort();
  const controller = new AbortController();
  current = controller;
  const order = await loadOrder(id, token, controller.signal);
  if (current === controller) showOrder(order);
}
```

**API FFCrate для переноса**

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

Смените заказ и доставьте предыдущий ответ после нового.

### Прогресс загрузки и публикация файла

Пусть UI подписывается на прогресс по ключу операции. Проверяйте размер/хеш staged-файла до замены, а частичный ответ обрабатывайте отдельно.

**Исходная интеграция**

```typescript
const response = await api.get("/orders/1042/report.pdf", {
  responseType: "blob",
  onDownloadProgress: ({ loaded, total }) => renderProgress(loaded, total),
});
await publishReport(response.data);
```

**API FFCrate для переноса**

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

Прервите загрузку, восстановите, затем проверьте, что старый файл читается до успешной публикации.

## Проверка результата

Сравните запросы с cookies и CORS, network error, abort и повтор после 401.

## Что поддерживается в FFCrate

В ffcrate-http нет общего API экземпляров и интерцепторов Axios.

[Документация FFCrate](/ru/api/#ffcrate-http) · [Первоисточник](https://axios-http.com/docs/intro)
