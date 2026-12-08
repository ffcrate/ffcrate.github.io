# AFNetworking → FFCrate

Library · Needs an adapter

33,311 GitHub stars at 2026-12-04. [Source of indicator](https://github.com/AFNetworking/AFNetworking)

## API mapping

| In the original draft | In the FFCrate |
| --- | --- |
| `AFHTTPSessionManager, AFJSONResponseSerializer` | HTTP port and parse result |
| `downloadTask, NSProgress, cancel` | FFCrate Transfer, Staging, Identity |

## Port the feature

Save NSURLSession contracts and response serialization while you move the screen, take time out, repeat and errors to the service, connect ffcrate-transfer for large downloads.

### Session manager and serialization

Move baseURL and serialization rules, share statuses and errors in the client's Rust functions.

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

Compare 200, 404 and incompatible Content-Type.

### Cancel, Progress and Files

Keep progress separate from the final path. Check the data before posting, clear staging on your policy when canceled.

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

Cancel the download at 50% and check that the old file is intact.

## Verify the result

Compare canceling a request when the controller is closed and restarting it with a partially downloaded file.

## What FFCrate supports

The project is archived. When migrating the logic of transport, focus on the supported system binding.

[FFCrate documentation](/api/#ffcrate-http) · [Primary source](https://github.com/AFNetworking/AFNetworking)
