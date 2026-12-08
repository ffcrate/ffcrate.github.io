# React Native MMKV → FFCrate

Library · Partial coverage

8,534 GitHub stars at 2026-12-04. [Source of indicator](https://github.com/margelo/react-native-mmkv)

## API mapping

| In the original draft | In the FFCrate |
| --- | --- |
| `MMKV getAllKeys, getString, delete` | Versioned Export and Store |
| `useMMKVString, addOnValueChangedListener` | Store and use_sync_external_store |

## Port the feature

In the current version, unload a neutral versioned set of keys and values. Open it in the Temporary Store and publish it atomically after checking, and transfer the secrets to ffcrate-secrets.

### Key Formats and Migration

Export the keys through a working MMKV. Save the types, Unicode values, and version, and re-read before publishing.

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

Try repeating after interruption and make sure that the old data remains readable.

### Simultaneous reading and listeners

Read the initial shot, and send notifications after the successful recording. Unload the secrets separately through a secure adapter.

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

Change the value from another screen and make sure the picture is updated.

[Example reference](/libraries/hooks/#api)

## Verify the result

Check for re-imports after interruption, types, Unicode values, and no diagnostic secrets.

## What FFCrate supports

FFCrate storage supports mmap on native hosts. MMKV binary format is incompatible.

[FFCrate documentation](/libraries/storage-options/) · [Primary source](https://github.com/margelo/react-native-mmkv)
