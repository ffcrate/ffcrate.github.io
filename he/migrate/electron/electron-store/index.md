# חנות אלקטרונית FFCrate

ארכיון תגיות: Partial Cover

5,032 GitHub כוכבים ב 2026-12-04. [מקור אינדיקטור](https://github.com/sindresorhus/electron-store)

## מיפוי ממשקים

| בטיוטה המקורית | FFCrate |
| --- | --- |
| `schema, defaults, migrations` | חנות ו-Verification |
| `onDidChange, watch, clear` | פלאש צילום |

## הסבת התכונה

תאר את ה-schema/defaults ואת נתיב הנתונים של המשתמש. העתק את התמונה הישנה, לייבא את הערכים עם הגרסה, ולשים את הסודות באחסון המערכת.

### תגית: schema and ברירת מחדל

התאמת הדיאגרמה הנוכחית ונעלמת / Default.Publish את הגרסה החדשה רק לאחר קריאה מלאה ובדיקה.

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

מוריד קובץ ישן עם שדות ריקים ומפספסים.

### הגדרות במספר חלונות

הגדר מקור הגדרה יחיד לכל המקרים. כתוב את פעולת האפס כפעולה נפרדת.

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

איפוס הגדרות בחלון אחד ובדוק את השני.

[תיעוד הדוגמה](/he/libraries/hooks/#api)

## בדקו את התוצאה

בדוק יבוא לאחר כניסה מופרכת, הגירה מוגברת, ומחזור שתי עיניים.

## במה FFCrate תומך

פורמט החנות האלקטרונית ומנגנון השינוי לא אותו הדבר כמו חנות FFCrate.

[תיעוד FFCrate](/he/libraries/storage-options/) · [מקור ראשוני](https://github.com/sindresorhus/electron-store)
