# shared_preferences → FFCrate

Library · Partial coverage

## API mapping

| In the original draft | In the FFCrate |
| --- | --- |
| `getString, getBool, setInt` | Store and version keys |
| `reload, SharedPreferencesAsync` | subscribing |

## Port the feature

Unload keys and types in a transitional release. Import to a typed Store and store the migration version. Secrets and big data take from preferences.

### Keys and types

Write down default and key type. The presence of a key and its false/0 are different states when reading old data.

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

Check the new profile without keys and update with false/0.

### Consistency of the image

For multiple owners, synchronize reading after recording. Give observers one shot of the version.

`use_sync_external_store.rs`

```rust
use ffcrate::{
    Node, component,
    hooks::{Scope, StoreSignal},
    view,
};
use std::cell::{Cell, RefCell};

thread_local! {
    static REVISION: Cell<u32> = const { Cell::new(0) };
    static LISTENER: RefCell<Option<StoreSignal>> = const { RefCell::new(None) };
}

// A single subscription for this example. Use a listener map for multiple mounts.
#[component]
fn status(cx: &mut Scope<'_>) -> Node {
    let revision = use_sync_external_store(
        (),
        |signal| {
            LISTENER.with_borrow_mut(|listener| *listener = Some(signal));
            Box::new(|| LISTENER.with_borrow_mut(|listener| *listener = None))
        },
        || REVISION.get(),
        || 0,
    );
    let refresh = on_press(|_| {
        REVISION.set(REVISION.get().saturating_add(1));
        LISTENER.with_borrow(|listener| {
            if let Some(signal) = listener {
                signal.notify();
            }
        });
    });
    view! { <Button action={refresh} label={format!("Revision {revision}")} /> }
}
```

**Check your changes**

Update the setting from a different window and check both scenes.

[Example reference](/libraries/hooks/#api)

## Verify the result

Check the old version of the file, default values, parallel access and re-import after an accident.

## What FFCrate supports

The general format of the platform preferences is not directly compatible with the Store.

[FFCrate documentation](/libraries/storage-options/) · [Primary source](https://pub.dev/packages/shared_preferences)
