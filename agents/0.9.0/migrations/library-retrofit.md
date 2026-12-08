# Retrofit / OkHttp → FFCrate

Library · Needs an adapter

43,945 GitHub · Retrofit stars at 2026-12-04. [Source of indicator](https://github.com/lysine-dev/retrofit)

## API mapping

| In the original draft | In the FFCrate |
| --- | --- |
| `@GET, @Path, Converter, OkHttp Interceptor` | HTTP port, DTO and general headers |
| `Call.cancel, enqueue, retryOnConnectionFailure` | cancellation adapter and launch ID |

## Port the feature

Save annotated method contracts, nullable fields, serialization, and error codes. Translate calls to the repository's Rust interface and leave the transport to the configured host until the API is implemented.

### Signatures, Converters and Interceptors

Put path parameters, response type and header set into Rust function. Leave body processing converters at the border.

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

Compare bind parameter, status, and decoding error.

### Cancel, Repeat and Error Call

Do not change the behavior of mutations during timeout. Cancel the active key, and re-check the late response.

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

Simulate timeout with repeat GET and cancel before response.

## Verify the result

Compare the call to auth, refresh token, multipart, response timeout, and cancellation when navigating.

## What FFCrate supports

Full Retrofit-like HTTP APIs and interceptors are not yet included in ffcrate-http.

[FFCrate documentation](/api/#ffcrate-http) · [Primary source](https://github.com/square/retrofit)
