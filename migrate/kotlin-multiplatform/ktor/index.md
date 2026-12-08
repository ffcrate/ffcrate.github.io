# Ktor Client → FFCrate

Library · Needs an adapter

14,587 GitHub · Ktor stars at 2026-12-04. [Source of indicator](https://github.com/ktorio/ktor)

## API mapping

| In the original draft | In the FFCrate |
| --- | --- |
| `HttpClient, defaultRequest, ContentNegotiation` | HTTP port and DTO codec |
| `HttpRequestRetry, suspend, cancel` | Request ID, retry processing and cancellation |

## Port the feature

Save request/response contract, engine, ContentNegotiation, auth, and cancellation. For files, use ffcrate-transfer. For APIs, port the network adapter under contract or leave Ktor outside KMP.

### HttpClient and Plugins

Set the logic of Content-Type, headers, and timeout with the adapter. Move the client codec of requests and responses separately.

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

Check out the invalid JSON, 403 and installed header.

### Coroutines, retry and queue

Save the rules for repeating by method and reason for failure, especially for recording. An outdated response should not replace the view.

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

Repeat the timeout and check for no double mutation.

## Verify the result

Check the typed teleresponse, CORS, cookies, retry after 401 and timeout.

## What FFCrate supports

There is no common equivalent of plugin pipeline and WebSocket API in ffcrate-http.

[FFCrate documentation](/api/#ffcrate-http) · [Primary source](https://ktor.io/docs/client-create-new-application.html)
