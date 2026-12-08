# מודל / ModelRc FFCrate

API וסטנדרטים - כיסוי חלקי

## מיפוי ממשקים

| בטיוטה המקורית | FFCrate |
| --- | --- |
| `ModelRc, VecModel, set_row_data` | צילום: |
| `for model, ListView` | FlashList או VirtualRows |

## הסבת התכונה

החלפת מודלRc עם תמונה של נתונים, ו- חתירה_changed עם הודעה לבעלים של הסצנה. Explicitly לציין את מזהה הקו ולבחור FlashList או VirtualRows.

### מודל, עדכונים ומפתחות

תאשר את הצרכנים כאשר תשנה את המודל. שמור על מצב העריכה על המפתח, לא את המדד המשתנה.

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

הכנס את השורה בהתחלה לאחר עריכה השלישית.

[תיעוד הדוגמה](/he/libraries/hooks/#api)

### חזור ו-Virtualization

תאר את גובה הקו ואת השיטה של קבלת הקווים הגלויים.אחסן את הבחירה בנפרד מן המיקום.

`virtual_rows.rs`

```rust
use ffcrate::{Node, hooks::Scope, view};

fn virtual_rows(_cx: &mut Scope<'_>) -> Node {
    let rows: Vec<_> = (1..=40)
        .map(|i| {
            view! {
                <Row padding={6.0} gap={14.0}>
                    <Text text={format!("Entry {i:02}")}/>
                    <Text text={format!("{} items", 300 + i * 8)}/>
                </Row>
            }
        })
        .collect();
    view! { <VirtualRows key={14} height={161.0} row_height={32.0} overscan={3}>{rows}</VirtualRows> }
}
```

**בדיקת השינויים**

Scroll עד אמצע ולשנות את ההרכב של המודל.

[תיעוד הדוגמה](/he/components/virtual-rows/)

## בדקו את התוצאה

בדוק את ה-Surg/remove באמצע, לעבור ולערוך את המחרוזת הגלויה לאחר לגלול.

## במה FFCrate תומך

אירועים נקודתיים של Slint ModelTracker ומודלים מופרעים נכתבים באופן ידני.

[תיעוד FFCrate](/he/libraries/layout/) · [מקור ראשוני](https://docs.slint.dev/latest/docs/rust/slint/trait.Model)
