# FFCrate

ניתן להעביר ספרייה

14,776 GitHub כוכבים ב 2026-12-04. [מקור אינדיקטור](https://github.com/vuejs/pinia)

## מיפוי ממשקים

| בטיוטה המקורית | FFCrate |
| --- | --- |
| `defineStore, state, actions` | סוג המדינה ופעולה |
| `getters, storeToRefs, $subscribe` | use_memo ו- use_sync_external_store |

## הסבת התכונה

להעביר מצב / פעולות ל Rust , מקבלים לעזוב עם תכונות נקיות, ולשתף תמונות באמצעות מנויים.עבור השימושStore מחוץ למרכיב, להעביר את הקישור לחנות במפורש או באמצעות שירותים.

### סטטוס ופעולות

שמור מקרה נפרד של כל חנות ומעברים מפורשים. פטך חל באמצעות הודעות enum או לכתוב Rust שדות.

`typed_state.rs`

```rust
#[derive(Clone, Debug, Default, PartialEq, Eq)]
struct Orders {
    selected: Option<u64>,
}

enum Message {
    Select(u64),
    Leave,
}

fn reduce(state: &mut Orders, message: Message) {
    state.selected = match message {
        Message::Select(id) => Some(id),
        Message::Leave => None,
    };
}
```

**בדיקת השינויים**

חזור על השינוי והתיקון של ההזמנה שנבחרה.

### Getters, מנויים ו-SSR

הוסף תמונה של מצב המקור ב-SSR, צור אותו על פי בקשה כך שערכי המשתמש אינם נפרדים.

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

פתח שני מפגשים עצמאיים SSR ושידרג חנות אחת.

[תיעוד הדוגמה](/he/libraries/hooks/#api)

## בדקו את התוצאה

בדוק עבור מוטציות לא מחייבות, מנוי שדה יחיד, שינוי טווח ואינטראקציה HMR.

## במה FFCrate תומך

Plugins Pinia ו Vue devtools אינם מבוצעים.

[תיעוד FFCrate](/he/libraries/hooks/) · [מקור ראשוני](https://pinia.vuejs.org/introduction.html)
