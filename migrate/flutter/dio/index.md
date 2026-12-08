# Dio → FFCrate

Library · Needs an adapter

12,844 GitHub stars at 2026-12-04. [Source of indicator](https://github.com/cfug/dio)

## API mapping

| In the original draft | In the FFCrate |
| --- | --- |
| `Dio, BaseOptions, Interceptors` | HTTP Port and Rust Middleware Policy |
| `CancelToken, onReceiveProgress` | Cancellation of transport, ID and progress events |

## Port the feature

Save authorization policies, timeout, retry, interceptors, and cancellation for shared HttpClient applications. For larger files, use ffcrate-transfer with SHA-256 verification.

### BaseOptions, Headers and Interceptors

Put the base URL and auth header into the client adapter, status processing into Result, and confirm method and header support for each host.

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

Compare 2xx, timeout and 401 with fixed transport.

### CancelToken and Progress

Cancel the IO where possible.The model separately checks the ID so that a late response does not update another order.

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

Stop downloading when leaving and deliver a late response.

## Verify the result

Run the refresh token exactly once, time out, repeat the request, change the network and cancel the transfer.

## What FFCrate supports

The current ffcrate-http is focused on HTTPS downloads and limited trial. There is no complete HTTP API with interceptor pipeline.

[FFCrate documentation](/api/#ffcrate-http) · [Primary source](https://pub.dev/packages/dio)
