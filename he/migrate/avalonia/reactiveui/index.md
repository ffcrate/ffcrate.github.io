# FFCrate

הספרייה צריכה מתאם

8,558 GitHub כוכבים 2026-12-04. [מקור אינדיקטור](https://github.com/reactiveui/ReactiveUI)

## מיפוי ממשקים

| בטיוטה המקורית | FFCrate |
| --- | --- |
| `ReactiveObject, WhenAnyValue` | use_sync_external_store ו- memo |
| `ReactiveCommand, WhenActivated, Dispose` | use_effect וניקוי |

## הסבת התכונה

השווה את ReactiveCommand, כאשר כלואה, ואת היקף ההפעלה עם מדינה ומנויים. לאסוף בנפרד מפחיתים, תופעות לוואי מותאמות אישית וטיפול שגיאות.

### מדינה פעילה ובוחרים

עדכון התמונה הבלתי-מוגדרת של המודל על פי השינויים הרצויים, מגביל את ההשוואה להקרנה של השדות הרצויים.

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

2 שינויים בשורה צריכים לתת את התמונה האחרונה.

[תיעוד הדוגמה](/he/libraries/hooks/#api)

### פיקוד פעיל והפעלה

זמינות פיקוד העברה למנויים של אזור הפעלה סגור כדי לנקות.

`use_effect.rs`

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn editor(cx: &mut Scope<'_>) -> Node {
    let field = use_element_ref();
    use_effect((), move |commands| {
        field.focus(commands);
        None
    });
    view! { <Input reference={field} placeholder="Draft" /> }
}
```

**בדיקת השינויים**

להפעיל מחדש את המסך ובדוק מנוי אחד.

[תיעוד הדוגמה](/he/libraries/hooks/#api)

## בדקו את התוצאה

בדוק פקודות ביטול בטיפול, לשחזר נכסים, להתמקד וטעייה לאחר הפליטה מאוחרת.

## במה FFCrate תומך

לוחות הזמנים של Rx ורשתות חישוב ReactiveUI משוכפלים בקצה של תרחיש מסוים.

[תיעוד FFCrate](/he/libraries/hooks/) · [מקור ראשוני](https://www.reactiveui.net/docs/)
