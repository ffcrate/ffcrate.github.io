# תגית: FFCrate

ניתן להעביר API וסטנדרטים

## מיפוי ממשקים

| בטיוטה המקורית | FFCrate |
| --- | --- |
| `@Observable, @State, withObservationTracking` | מדינה וסקוט, חישוב באמצעות תמונה |
| `Observation callbacks, @Bindable` | `StoreSignal, use_sync_external_store` |

## הסבת התכונה

לאסוף תמונה בלתי-מוגדרת של מדינה. עבור Binding, לכתוב פעולה במקום לשתף קישור מודולי.עבור תצפיות מחוץ לעץ, use_sync_external_store.

### מודל, מדינה וקריאה

קח את הקלטים המשתנים מתוך האובייקט שאתה מסתכל, ואת הבחירה של מקרה אחד הוא מספיק כמו המדינה שלך.

`use_state.rs`

```rust
use ffcrate::{Node, component, view};

#[component]
fn counter() -> Node {
    let count = use_state(|| 0_u32);
    let add = on_press(|event| {
        count.update(event, |value| value.saturating_add(1));
    });
    view! { <Button action={add} label={format!("Count {}", count.get())} /> }
}
```

**בדיקת השינויים**

בדוק את השינוי של שני אובייקטים עצמאיים.

[תיעוד הדוגמה](/he/libraries/hooks/#api)

### הקשר למודל הקיים

בעוד המקור סוויפט נשמר, לאחר תמונה קלה לאחר השינוי, לשמור ולנקות את המנוי בגבול.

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

משנה את המודל מחוץ למסך ולוודא לעדכן.

[תיעוד הדוגמה](/he/libraries/hooks/#api)

## בדקו את התוצאה

שמור את המסך לאחר החלפת האובייקט, להשוות את העדכון של מנויים בודדים ואת הטריות של הערך.

## במה FFCrate תומך

אין מעקב קריאה אוטומטי של @Observable ב Rust.

[תיעוד FFCrate](/he/libraries/hooks/) · [מקור ראשוני](https://developer.apple.com/documentation/observation)
