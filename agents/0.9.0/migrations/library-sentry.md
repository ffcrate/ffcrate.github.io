# Sentry → FFCrate

Library · Partial coverage

1,828 GitHub · Sentry for React Native stars at 2026-12-04. [Source of indicator](https://github.com/getsentry/sentry-react-native)

## API mapping

| In the original draft | In the FFCrate |
| --- | --- |
| `breadcrumbs, release, environment` | Journal, assemblies metadata and export boundary |
| `captureException, beforeSend, symbolication` | Local report, filter and export border |

## Port the feature

Transfer the breadcrumbs and build ID to your local Journal, enable the fee for the desired platform events. Export and server symbolism connect at the product boundary.

### Events, magazine and version

Define the local event diagram and the symbolization method according to the version, leave the aggregation and notifications in integration with the selected service.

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

Make sure that the record from the new version is matched to the desired build.

### Errors, privacy and unloading

Save the event type, status and available build link. Filter values before recording and send under an explicit contract.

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

Create a test glitch, pick up the report after the restart, and compare the camouflage fields.

## Verify the result

Record the drop in the test process, check the recovery of the log and match the symbols of the build version.

## What FFCrate supports

FFCrate has local diagnostics, and aggregation, symbolization, and tracing between services remain the external contour.

[FFCrate documentation](/api/#ffcrate-diagnostics) · [Primary source](https://docs.sentry.io/platforms/react-native/)
