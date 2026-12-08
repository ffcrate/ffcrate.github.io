# FFCrate

ארכיון תגיות: Partial Cover

337,515 npm) @tauri-apps/plugin-house הורדות עבור 2026-11 - 2026-1202. [מקור אינדיקטור](https://api.npmjs.org/downloads/point/2026-11-26:2026-12-02/@tauri-apps/plugin-store)

## מיפוי ממשקים

| בטיוטה המקורית | FFCrate |
| --- | --- |
| `Store.deserialize, LazyStore, entries` | מבחן |
| `onKeyChange, set, save` | `StoreSignal, use_sync_external_store` |

## הסבת התכונה

הייצוא לשעבר JSON Store תחת גרסת התוכנית.התאמה ערכים והתנהגות עצלנית/default, יבוא ל- ffcrate-storage עם הסמן האטומי.

### אחסון נתונים ויצוא נייטרלי

שמור את המפתחות ואת הסוגים שלהם, לספור את היצוא על עותק הפרט, להוציא את הסודות מההגדרה הכללית.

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

**בדיקת השינויים**

בדוק את הגרסה הלא ידועה ולהציל את Unicode.

### מנוי והקלטה של הגדרות

הטמיעו את התמונה לאחר יישום השינויים לאחסון. Unsubscribe the UI מהמקרה שבו אתם קרובים.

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

**בדיקת השינויים**

לשנות את ההגדרה מהחלון השני.

[תיעוד הדוגמה](/he/libraries/hooks/#api)

## בדקו את התוצאה

בדוק את הריצה הראשונה ללא קובץ, rerun כאשר נקטע, ולשמור את העותק הישן.

## במה FFCrate תומך

Native Store FFCrate אינו קורא באופן אוטומטי את התוסף JSON.

[תיעוד FFCrate](/he/libraries/storage-options/) · [מקור ראשוני](https://v2.tauri.app/plugin/store/)
