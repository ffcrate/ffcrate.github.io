# URLSession → FFCrate

APIs and standards · Partial coverage

## API mapping

| In the original draft | In the FFCrate |
| --- | --- |
| `URLSession.data(for:), URLRequest` | HTTP port and Result |
| `background session, downloadTask, resumeData` | ffcrate-transfer, staging and journal |

## Port the feature

Save the URLSession configuration, delegate and background session ID as part of the Apple host. For the app, stream to ffcrate-transfer, leave server requests to a dedicated adapter.

### Task, URLRequest and HTTP Statuses

Take the timeout and delegate processing out of the UI. For general methods, save native transport behind the contract.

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

Compare redirect, 304, and network error.

### Files, ETags and Recovery

To download after suspension, use supported OS backend. Save checkpoint before transferring ownership, publish the file after checking.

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

Stop the application and check the result after it is returned.

## Verify the result

Check post-suspension work, delegate re-delivery when restarted, and reaction to the new ETag.

## What FFCrate supports

FFCrate covers the download script. HTTP cookies/auth and custom session delegate are stored behind the bridge.

[FFCrate documentation](/api/#ffcrate-transfer) · [Primary source](https://developer.apple.com/documentation/foundation/urlsession)
