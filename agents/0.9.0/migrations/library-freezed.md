# Freezed → FFCrate

Library · Needs an adapter

2,198 GitHub stars at 2026-12-04. [Source of indicator](https://github.com/rrousselGit/freezed)

## API mapping

| In the original draft | In the FFCrate |
| --- | --- |
| `@freezed, union, copyWith` | `Rust struct, enum, pattern matching` |
| `fromJson, toJson, unionKey` | DTO and Versionized Analysis |

## Port the feature

Compare union variants with Rust enum, value objects with struct. Define Clone/PartialEq and the serialization scheme separately from UI.

### Records, unions and copyWith

Error or action options enum, equality fields - explicit Rust-types. CopyWith replace the desired structural record.

`typed_state.rs`

```rust
#[derive(Clone, Debug, Default, PartialEq, Eq)]
struct Orders {
    selected: Option<u64>,
}

enum Message {
    Select(u64),
    Leave,
}

fn reduce(state: &mut Orders, message: Message) {
    state.selected = match message {
        Message::Select(id) => Some(id),
        Message::Leave => None,
    };
}
```

**Check your changes**

Check all branches of the old when/map on fixtures.

### Serialization and compatibility

Save wire names, enum values and historical nullable fields. Enter the export version when you change the scheme.

`versioned_import.rs`

```rust
use std::collections::BTreeMap;

#[derive(Default, Debug, PartialEq, Eq)]
struct Preferences {
    compact: bool,
    limit: u32,
}

fn read_export(fields: &BTreeMap<String, String>) -> Result<Preferences, &'static str> {
    if fields.get("version").map(String::as_str) != Some("1") {
        return Err("unsupported export version");
    }
    Ok(Preferences {
        compact: fields
            .get("compact")
            .ok_or("missing compact")?
            .parse()
            .map_err(|_| "invalid compact flag")?,
        limit: fields
            .get("limit")
            .ok_or("missing limit")?
            .parse()
            .map_err(|_| "invalid page limit")?,
    })
}
```

**Check your changes**

Decode the old payload, the unfamiliar option, and the missing value.

## Verify the result

Check out the round-trip of an existing JSON, unknown tag, nullability, and variant matching tests.

## What FFCrate supports

The Dart generator and its JSON convention do not run inside Cargo.

[FFCrate documentation](/guides/project-structure/) · [Primary source](https://pub.dev/packages/freezed)
