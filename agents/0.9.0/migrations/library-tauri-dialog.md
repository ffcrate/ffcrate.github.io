# Tauri Dialog → FFCrate

Library · Partial coverage

1,595,452 npm · @tauri-apps/plugin-dialog downloads for 2026-11-26 – 2026-12-02. [Source of indicator](https://api.npmjs.org/downloads/point/2026-11-26:2026-12-02/@tauri-apps/plugin-dialog)

## API mapping

| In the original draft | In the FFCrate |
| --- | --- |
| `open, filters, directory` | ffcrate-pickers and typed Request |
| `save, ask, confirm` | System picker, Dialog, staged file |

## Port the feature

Match open/save, document types, multiple choice and the source of the standard folder. Link the resulting file to the scene through the typed result.

### Selection of file to be opened

Specify the type of resource selected and filters by OS. Process the result of the cancellation separately from the unavailable function.

`system_capability.rs`

```rust
use ffcrate::system::{Operation, Reply, Request, Status};

fn capabilities(action_id: u64) -> Request {
    Request::capabilities(action_id)
}

fn result(encoded: &str, operation: Operation) -> Result<bool, String> {
    let reply = Reply::decode(encoded).ok_or("Invalid host reply")?;
    if reply.status != Status::Ready {
        return Err(reply
            .message()
            .unwrap_or("Operation unavailable")
            .to_owned());
    }
    Ok(reply.supports(operation))
}
```

**Check your changes**

Check the selection, cancellation and unavailability of pickers on the host.

### Conservation and confirmation

Save a clear name, extension check, and replacement request. Publish content that has already been verified with OS rules in mind.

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

Check the refusal to overwrite and save to an inaccessible folder.

## Verify the result

Check cancellation, selecting multiple files, and recording after explicitly choosing a path.

## What FFCrate supports

File access and system permissions depend on the platform.

[FFCrate documentation](/api/#ffcrate-pickers) · [Primary source](https://v2.tauri.app/plugin/dialog/)
