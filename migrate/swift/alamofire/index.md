# Alamofire → FFCrate

Library · Needs an adapter

42,396 GitHub stars at 2026-12-04. [Source of indicator](https://github.com/Alamofire/Alamofire)

## API mapping

| In the original draft | In the FFCrate |
| --- | --- |
| `AF.request, validate, responseDecodable` | HTTP port and status verification |
| `RequestInterceptor, RetryPolicy, cancel` | explicit policy of repetition and ID |

## Port the feature

Move the request builders, response validation, retry and token adapter to the HTTP service interface. For verifiable downloads, use ffcrate-transfer, linking the cancellation to the owner.

### Requests, validation and decoding

Identify the way you encode parameters, headers, JSON DTO and status behavior. For stored Apple transport, make a narrow adapter.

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

Check 201, 401 and the battered body.

### Interceptor, adapter and cancellation

Separate authorization from retry. Cancel request and protect the model from a late event are checked separately.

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

Open another order at the time of updating the token.

## Verify the result

Check out 401/429 codes, two parallel refresh operations, progress, and outdated callbacks.

## What FFCrate supports

Interceptor and serialization requests remain the application API or Apple Bundle.

[FFCrate documentation](/api/#ffcrate-http) · [Primary source](https://alamofire.github.io/Alamofire/)
