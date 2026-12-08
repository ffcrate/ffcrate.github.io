# RxJS FFCrate

הספרייה צריכה מתאם

31727 כוכבי GitHub ב 2026-12-04. [מקור אינדיקטור](https://github.com/ReactiveX/rxjs)

## מיפוי ממשקים

| בטיוטה המקורית | FFCrate |
| --- | --- |
| `Observable, BehaviorSubject, unsubscribe` | `use_sync_external_store, StoreSignal` |
| `switchMap, combineLatest, debounceTime` | שאילתת זהות, תפקוד נקי, Timer |

## הסבת התכונה

להעביר את ההתנהגות של כל צינור כחוזה. סמן מתגמפה כביטול של עבודה קודמת, concatMap בתור תור, שיתוף פעולה כתמונה של חיים שלמים, לספק אירועים הקלד.

### Snapshots and Clearing מנויים

למקם את המתאם בין הזרם לבין התמונה, לפרסם רק ערכים שיכולים לשנות את הממשק, ולא להירשם מנויים מחזור חיים.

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

לאחר האירוע הראשון, בדוק את הערך הראשוני והביטול.

[תיעוד הדוגמה](/he/libraries/hooks/#api)

### שילוב ותשובות מיושנות

להעביר את תנאי ביטול והחלפת המקור. Input fusion וסינון תגובה צריך להיות פונקציות נפרדות.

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

2 בקשות ותוצאה מאוחרת אחת.

## בדקו את התוצאה

השוו את העקבות כאשר מדובר ב-Repressure, backpressure, ו-one Source Error.

## במה FFCrate תומך

הספרייה האוניברסלית ולוח הזמנים של RxJS אינם זמינים ב FFCrate.

[תיעוד FFCrate](/he/libraries/worklets/) · [מקור ראשוני](https://rxjs.dev/guide/overview)
