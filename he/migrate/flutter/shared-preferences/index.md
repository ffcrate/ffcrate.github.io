# FFCrate

ארכיון תגיות: Partial Cover

## מיפוי ממשקים

| בטיוטה המקורית | FFCrate |
| --- | --- |
| `getString, getBool, setInt` | מפתחות חנות וגרסה |
| `reload, SharedPreferencesAsync` | המונחים: subscrib |

## הסבת התכונה

מקשי עומס וסוגים בשחרור מעבר.ייבוא למכולת מתוקנת ולאחסן את גרסת ההגירה.סודות ונתונים גדולים לוקחים מהעדפות.

### מפתחות וסוגים

לכתוב ברירת מחדל וסוג מפתח.נוכחות מפתח ו- 0 שקריות שלה הן מצבים שונים בעת קריאה של נתונים ישנים.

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

בדוק את הפרופיל החדש ללא מפתחות ועדכון עם שקר / 0.

### עקביות של התמונה

עבור בעלים מרובים, סינכרן קריאה לאחר הקלטה, תן לצופים ירייה אחת של הגרסה.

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

עדכון ההגדרה מחלון אחר ובדוק את שתי הסצנות.

[תיעוד הדוגמה](/he/libraries/hooks/#api)

## בדקו את התוצאה

בדוק את הגרסה הישנה של הקובץ, ערכי ברירת מחדל, גישה מקבילה ודיווח לאחר תאונה.

## במה FFCrate תומך

פורמט כללי של העדפות הפלטפורמה אינו תואם ישירות לחנות.

[תיעוד FFCrate](/he/libraries/storage-options/) · [מקור ראשוני](https://pub.dev/packages/shared_preferences)
