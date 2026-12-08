# Jackson → FFCrate

Library · Needs an adapter

2,378 GitHub · Jackson Core stars at 2026-12-04. [Source of indicator](https://github.com/FasterXML/jackson-core)

## API mapping

| In the original draft | In the FFCrate |
| --- | --- |
| `ObjectMapper, @JsonProperty, @JsonTypeInfo` | Rust struct/enum and codec |
| `@JsonIgnoreProperties, @JsonCreator, defaults` | checkable |

## Port the feature

Remove the rules for serializing Java objects and the name of each protocol field. Secure the external representation of the DTO with contract tests and transfer only the codecs required by the script.

### DTO, fields and polymorphism

Save wire names and discriminator values when transferring models. The generated enum of actions lead to the explicit branches.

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

Run away every historical type of object.

### Defaults and version compatibility

Determine what to do with unknown, missing, and null fields. Assign a version to the circuit when the meaning of the body changes.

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

Read the old fiction and the unsupported version.

## Verify the result

Compare the same JSONs for dates, nulls, unknown fields, enum and nested collections.

## What FFCrate supports

The server Jackson can be left behind the previous API. For Rust, explicitly select the serialization approach and its place in the build graph.

[FFCrate documentation](/guides/project-structure/) · [Primary source](https://github.com/FasterXML/jackson-core)
