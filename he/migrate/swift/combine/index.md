# המונחים: FFCrate

SDK צריך מתאם

## מיפוי ממשקים

| בטיוטה המקורית | FFCrate |
| --- | --- |
| `Publisher, sink, AnyCancellable` | תמונות חיצוניות |
| `switchToLatest, debounce, receive(on:)` | מבצע זיהוי ומפקדי מארחים |

## הסבת התכונה

הסר את Publisher/Subscriber, לוח הזמנים וכל Cancellable.המיר את הפלט הרצוי להודעות או לאחסן תמונה, ללא מרשם מהבעלים, לשמור על שגיאות ו-repressure semantics.

### הוצאה לאור: הכיור והביטול

תמיכה במנויי מחזור חיים וסוג שגיאה.כאשר אתה מפרסם לעתים קרובות, לקבוע אילו תמונות UI נדרשים.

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

להסיר את המסך ולוודא כי לא שינויים באים לאחר סגירת

[תיעוד הדוגמה](/he/libraries/hooks/#api)

### אופרות ושינויי זרימה

ברור ששינוי המקור הפעיל וקביעת קו המשלוח.בעלים של UI חל רק על התגובה הרצויה.

`query_result.rs`

```rust
#[derive(Default)]
struct Query<T> {
    active: u64,
    result: Option<Result<T, String>>,
}

impl<T> Query<T> {
    fn start(&mut self) -> u64 {
        self.active += 1;
        self.active
    }

    fn finish(&mut self, ticket: u64, result: Result<T, String>) -> bool {
        if self.active != ticket {
            return false;
        }
        self.result = Some(result);
        true
    }
}
```

**בדיקת השינויים**

לאחר שינוי המנוי, לספק תוצאה מאוחרת.

## בדקו את התוצאה

Replay עיכבה משלוח, ביטול וביטול מו"ל כושל, אשר נושא תגובה לאחר הסצינה סגור.

## במה FFCrate תומך

שילוב נשמר ב- Swift-bound או נכתב מחדש תחת החוזה.

[תיעוד FFCrate](/he/libraries/worklets/) · [מקור ראשוני](https://developer.apple.com/documentation/combine)
