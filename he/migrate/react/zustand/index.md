# FFCrate

ניתן להעביר ספרייה

59,165 כוכבי GitHub ב-2026-12-04. [מקור אינדיקטור](https://github.com/pmndrs/zustand)

## מיפוי ממשקים

| בטיוטה המקורית | FFCrate |
| --- | --- |
| `create, vanilla store, subscribe` | `use_sync_external_store, StoreSignal` |
| `useStore(selector), shallow, persist` | use_memo והמדינה הגירסה |

## הסבת התכונה

להעלות Rust - בית עם מדינה קלה. להחזיר את התמונה הלא-מוגדרית שנבחרה למנויים באמצעות use_sync_external_store, ונמשכת לתבנית שהוגדרה.

### יצירת חנות, להגדיר ולמנוי

הירשם ולקרוא את התמונה באופן נקי.מודל החנות יכול להישאר סוג Rust.

**Исходная интеграция**

```tsx
import { create } from "zustand";

const useRevision = create<{ value: number; refresh: () => void }>(
  set => ({ value: 0, refresh: () => set(state => ({ value: state.value + 1 })) }),
);
export function Revision() {
  const { value, refresh } = useRevision();
  return <button onClick={refresh}>Revision {value}</button>;
}
```

**API FFCrate для переноса**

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

עדכון מחוץ למרכיב צריך להגיע למנוי מבלי ליצור מחדש את המסך.

[תיעוד הדוגמה](/he/libraries/hooks/#api)

### בוחרים ומתמידים

שמור את הנגזרים על ידי קלט.כדי להמשיך, להעביר את המפתח, הגרסה ובחירת שדה לפני פתיחת יישום חדש.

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

בדוק את הירי החלקי ואת הגרסה הלא מתאימה של הקמרון.

## בדקו את התוצאה

לשנות את שני התחומים העצמאיים ולוודא שהצרכן השני לא יעודכן בהתחלה.

## במה FFCrate תומך

תוכנית סידוריזציה, אמצעי זהירות ומקור הזמן נקבעים על ידי היישום.

[תיעוד FFCrate](/he/libraries/hooks/#api) · [מקור ראשוני](https://zustand.docs.pmnd.rs/)
