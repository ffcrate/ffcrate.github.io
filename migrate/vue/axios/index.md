# Axios → FFCrate

Library · Needs an adapter

109,527 GitHub stars at 2026-12-04. [Source of indicator](https://github.com/axios/axios)

## API mapping

| In the original draft | In the FFCrate |
| --- | --- |
| `axios.create, baseURL, params, timeout` | Port Http, Request, Response |
| `axios.get<T>, AxiosError, validateStatus` | Result<Dto, Error> and explicit status check |
| `interceptors.request/response, refresh` | Http adapter and typed service |
| `AbortController, signal, CancelToken` | Cancellation of transport + ID request |
| `onDownloadProgress, responseType: blob` | ffcrate-transfer, staging and integrity check |

## Port the feature

Save base URLs, defaults, cancellations, and response adapters. Separate browser-based HTTP and file downloads, define DTO and error policies separately from the scene.

### Copy, URL and headers

Transfer the instance settings to the adapter. Write down the query serialization rules and the base URL. ffcrate-http provides system boot and range, an arbitrary API requires a transport adapter.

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

**Check your changes**

Fill the URL with Unicode and space, compare serialization on the client and test server.

### HTTP statuses and decoding

Check the validateStatus contract, provide DTO after decoding bytes. Distinguish between transport failure and HTTP status.

**Check your changes**

Expect separate results for 200, 404, 422, timeout, and broken JSON.

### Interceptors, Auth and Repetition

Set header preparation before send, 401 processing after. Update the token do on one active update with limited repetition.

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

**Check your changes**

Deliver two 401 responses at once and check one refresh.

[Example reference](/libraries/hooks/#api)

### Cancellation and Outdated Responses

Send the supported cancellation signal to the transport. When you return the response, update the model only for the active ID, including the error branch.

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

**Check your changes**

Change the order and deliver the previous answer after the new one.

### Upload progress and file publication

Let the UI sign up for progress on the operation key. Check the size/hash of the staged file before being replaced, and process the partial response separately.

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

**Check your changes**

Interrupt the download, restore, then check that the old file is read before successful publication.

## Verify the result

Compare requests with cookies and CORS, network error, abort and repeat after 401.

## What FFCrate supports

ffcrate-http does not have a common API for Axios instances and interceptors.

[FFCrate documentation](/api/#ffcrate-http) · [Primary source](https://axios-http.com/docs/intro)
