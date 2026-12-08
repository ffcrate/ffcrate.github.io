# המונחים: FFCrate

ארכיון תגיות: Partial Cover

456 GitHub כוכבים ב 2026-12-04. [מקור אינדיקטור](https://github.com/ionic-team/ionic-storage)

## מיפוי ממשקים

| בטיוטה המקורית | FFCrate |
| --- | --- |
| `Ionic Storage create, drivers, keys` | גרסה:יצוא וחנות |
| `get, set, remove, ready` | זמינות צילום ו- StoreSignal זמינות |

## הסבת התכונה

שמור את שם החלל, את המפתח schema, ואת היצוא המפורש של הנתונים של האפליקציה הקיימת.פריד את מסד הנתונים, ההעדפות והסודות הילידים, ולקשר את האחסון של הדפדפן למקור.

### הנהג, סוג הערך וההגירה

לזהות את הנהג האמיתי שאתה בוחר.חסוך את הסוגים ואת הכללים של המפתח החסר עד שנכתב לשכבה חדשה.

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

ייצוא כניסה אחת מ-SQLite ומנהג הדפדפן והשוואה.

### מעקב ושיקום

להפוך את מדינת המגף הראשונה להודיע ל- UI לאחר הקלטת הושלמה. דילול את המטמון הממושך ואת המדינה הנצחית.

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

Run ללא רשת ושיקום המדינה לאחר הפעלה מחדש של

[תיעוד הדוגמה](/he/libraries/hooks/#api)

## בדקו את התוצאה

בדוק עדכונים עם נתוני משתמשים, יבוא חוזר ונהגי פלטפורמה שונים.

## במה FFCrate תומך

פורמט בינארי של הנהג הישן תלוי בפלטפורמה. בדוק את עותק הנתונים לפני המעבר.

[תיעוד FFCrate](/he/libraries/storage-options/) · [מקור ראשוני](https://github.com/ionic-team/ionic-storage)
