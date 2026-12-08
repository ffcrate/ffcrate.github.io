# Bloc / Flutter_bloc - FFCrate

ניתן להעביר ספרייה

12,496 כוכבי GitHub ב 2026-12-04. [מקור אינדיקטור](https://github.com/felangel/bloc)

## מיפוי ממשקים

| בטיוטה המקורית | FFCrate |
| --- | --- |
| `Bloc, Cubit, emit` | סצנות וסוגי הודעות |
| `BlocBuilder, BlocListener, buildWhen` | צילום: Skpe, use_effect |

## הסבת התכונה

השאירו אירועים ושינויים ברורים נכון לעכשיו. BlocBuilder מוחלפת על ידי מנוי לצילום, Bloc Listener מוחלפת על ידי אפקט ניקוי, repository מוחלפת על ידי שירות אדיב.

### אירועים, מדינות ופלט

השוואת מצבים ואירועים, שמירה על סדר העיבוד שלהם, כתיבת פקודות ואפקטים ברשת מן החלק הנקי.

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

להפעיל את אותה היסטוריה של הודעה ולהשוות את התוצאה.

### BlocBuilder, Consumer and Side Effects

המסך קורא את התמונה, פעולת הניווט והחטיף מבצעים פקודה נפרדת. השתמש בהקרנה הנדרשת כדי להגביל את העדכונים.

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

התמונה החדשה מעדכנת את UI מבלי להחזיר את הפיקוד הישן.

[תיעוד הדוגמה](/he/libraries/hooks/#api)

## בדקו את התוצאה

השווה את רצף המדינות כאשר שני האירועים מתפרשים והמסך נסגר.

## במה FFCrate תומך

עדיפות על ידי סוג אירוע ו debounce חייב להיות מוגדר בנספח.

[תיעוד FFCrate](/he/libraries/core/) · [מקור ראשוני](https://bloclibrary.dev/)
