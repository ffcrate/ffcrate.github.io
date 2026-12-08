# electron-store → FFCrate

Library · Partial coverage

5,032 GitHub stars at 2026-12-04. [Source of indicator](https://github.com/sindresorhus/electron-store)

## API mapping

| In the original draft | In the FFCrate |
| --- | --- |
| `schema, defaults, migrations` | Store and Verification |
| `onDidChange, watch, clear` | flashshot |

## Port the feature

Describe the schema/defaults and the user data path. Copy the old snapshot, import the entries with the version, and put the secrets in the system storage.

### File, schema and defaults

Match the current diagram and missing/default.Publish the new version only after full reading and checking.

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

Download an old file with empty and missed fields.

### Settings in several windows

Publish a single setting source for all instances. Write the reset operation as a separate action.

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

Reset the settings in one window and check the other.

[Example reference](/libraries/hooks/#api)

## Verify the result

Check imports after interrupted entry, incremental migration, and two-window circulation.

## What FFCrate supports

The electron-store format and the onDidChange mechanism are not the same as the FFCrate Store.

[FFCrate documentation](/libraries/storage-options/) · [Primary source](https://github.com/sindresorhus/electron-store)
