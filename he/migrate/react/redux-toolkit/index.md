# Redux Toolkit / RTK Query FFCrate

ארכיון תגיות: Partial Cover

11249 כוכבי GitHub ב 2026-12-04. [מקור אינדיקטור](https://github.com/reduxjs/redux-toolkit)

## מיפוי ממשקים

| בטיוטה המקורית | FFCrate |
| --- | --- |
| `createSlice, createReducer, dispatch` | הודעה זו, הפחתה נטו |
| `Provider, useSelector, createApi` | use_memo, נמל נתונים |

## הסבת התכונה

ייצגו פעולות ונתונים באמצעות enums של Rust ו־reducers באמצעות פונקציות. שמרו סלקטורים וסדר middleware. הסבו בנפרד פסילה לפי תגיות ושחזור ב־RTK Query.

### Slice, Actions and Decr

שמור את הסימנטיקה של פעולות.אנימר תיקונים על ידי שינוי השדות Rust בתוך המקטין או עותק של המדינה.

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

Play בחר ועוזב על אותן קלטות.

### ספק, בוחרים ו- RTK Query

מקור תמונה הופך לקלט של בוחרים. Refetch, תגי cache ו-Microware RTK Query לפרק בנפרד בתאים הנתונים.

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

שולח את הפעולה ובדוק את הבוחרים הנוכחיים, מחדש וביטול בעת עזיבתו.

[תיעוד הדוגמה](/he/libraries/hooks/#api)

## בדקו את התוצאה

חידוש הרצף הרשום של פעולות ותוצאה של מוטציה אופטימית כאשר השרת נכשל.

## במה FFCrate תומך

FFCrate נותן מודל ומנויים, תוכנות ביניים Redux ו- cacheized Server יושמו על ידי היישום.

[תיעוד FFCrate](/he/libraries/hooks/) · [מקור ראשוני](https://redux.js.org/toolkit/rtk-query/overview)
