# תגובה Native MMKV FFCrate

ארכיון תגיות: Partial Cover

8,534 GitHub כוכבים ב 2026-12-04. [מקור אינדיקטור](https://github.com/margelo/react-native-mmkv)

## מיפוי ממשקים

| בטיוטה המקורית | FFCrate |
| --- | --- |
| `MMKV getAllKeys, getString, delete` | גרסה:יצוא וחנות |
| `useMMKVString, addOnValueChangedListener` | חנות ו- use_sync_external_store |

## הסבת התכונה

בגירסה הנוכחית, להקיש קבוצה נייטרלית של מפתחות וערכים.פתח אותו בחנות הזמנית ופרסם אותו באופן אטומי לאחר בדיקה, ולהעביר את הסודות ל- ffcrate-secrets.

### פורמטים מרכזיים וההגירה

ייצוא המפתחות באמצעות MMKV עובד להציל את הסוגים, ערכים Unicode וגרסה, וקריאה חוזרת לפני פרסום.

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

נסה לחזור לאחר ההפרעה, ודא כי הנתונים הישנים עדיין קריאים.

### קריאה סימולטנית ומאזינים

קראו את הירי הראשוני, ושלחו הודעות לאחר הקלטת המוצלחת. Unload the Secrets בנפרד באמצעות מתאם מאובטח.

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

לשנות את הערך ממסך אחר ולוודא שהתמונה מעודכנת.

[תיעוד הדוגמה](/he/libraries/hooks/#api)

## בדקו את התוצאה

בדוק לדיווחים מחדש לאחר ההפרעה, סוגים, ערכי Unicode, ואין סודות אבחון.

## במה FFCrate תומך

אחסון FFCrate תומך ב- mmap על מארחים מקומיים. MMKV binary פורמט אינו תואם.

[תיעוד FFCrate](/he/libraries/storage-options/) · [מקור ראשוני](https://github.com/margelo/react-native-mmkv)
