# @ionic/storage → FFCrate

Library · Partial coverage

456 GitHub stars at 2026-12-04. [Source of indicator](https://github.com/ionic-team/ionic-storage)

## API mapping

| In the original draft | In the FFCrate |
| --- | --- |
| `Ionic Storage create, drivers, keys` | Versioned Export and Store |
| `get, set, remove, ready` | snapshot and StoreSignal availability |

## Port the feature

Save the namespace, the key schema, and the explicit export of the existing app's data. Separate the native database, preferences, and secrets, and link the browser's storage to origin.

### Driver, value type and migration

Identify the actual driver you choose. Save the types and rules of the missing key until written to a new layer.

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

Export one entry from SQLite and from the browser driver and compare.

### Monitoring and recovery

Make the initial boot state and notify the UI after the recording is complete. Dilute the runtime cache and the long-lasting state.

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

Run without network and restore state after restart.

[Example reference](/libraries/hooks/#api)

## Verify the result

Check for updates with user data, repeat imports, and different platform drivers.

## What FFCrate supports

The binary format of the old driver depends on the platform. Check the copy of the data before switching.

[FFCrate documentation](/libraries/storage-options/) · [Primary source](https://github.com/ionic-team/ionic-storage)
