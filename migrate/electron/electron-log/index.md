# electron-log → FFCrate

Library · Partial coverage

1,478 GitHub stars at 2026-12-04. [Source of indicator](https://github.com/megahertz/electron-log)

## API mapping

| In the original draft | In the FFCrate |
| --- | --- |
| `log.transports.file, log.level` | Local Journal and Assembly ID |
| `main/renderer logs, scope` | Host diagnostics and typed export |

## Port the feature

Write down renderer/main contexts, file levels and rotation. Move lifecycle events to Journal and leave a user-readable diagnostic command.

### Records, levels and version

Reduce categories and fields to structured events. Assembling the explicit field to link the journal to the characters.

`release_input.rs`

```rust
use std::path::Path;

struct Release<'a> {
    platform: &'a str,
    version: &'a str,
    signed_bundle: &'a Path,
}

fn accept(manifest: &Release<'_>, expected_platform: &str) -> Result<(), &'static str> {
    if manifest.platform != expected_platform || manifest.version.is_empty() {
        return Err("release does not match the selected platform");
    }
    if !manifest.signed_bundle.is_file() {
        return Err("missing signed bundle");
    }
    Ok(())
}
```

**Check your changes**

Compare the new recording, reboot and artifact version.

### Collection and export of the report

Store the window and process tags in a log, send the unloading to an explicit command after the fields have been filtered.

`host_command.rs`

```rust
enum Command {
    OpenOrder(u64),
    Cancel,
}

fn decode(name: &str, payload: &str) -> Option<Command> {
    match name {
        "open-order" => Some(Command::OpenOrder(payload.parse().ok()?)),
        "cancel" if payload.is_empty() => Some(Command::Cancel),
        _ => None,
    }
}
```

**Check your changes**

Check the local report from two windows and hide sensitive fields.

## Verify the result

Check for the preservation of the latest events after the crash and the absence of secrets in the exported fields.

## What FFCrate supports

The aggregation server and application logging contexts remain part of the application.

[FFCrate documentation](/api/#ffcrate-diagnostics) · [Primary source](https://github.com/megahertz/electron-log)
