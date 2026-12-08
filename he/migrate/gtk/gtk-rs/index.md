# FFCrate

הספרייה צריכה מתאם

2,360 GitHub כוכבים ב 2026-12-04. [מקור אינדיקטור](https://github.com/gtk-rs/gtk4-rs)

## מיפוי ממשקים

| בטיוטה המקורית | FFCrate |
| --- | --- |
| `gtk4::Widget, gio::ListModel, composite template` | Node, View and Stage |
| `glib::clone!, connect_*, MainContext` | use_effect , StoreSignal ו-Mary |

## הסבת התכונה

שמור את מודל הנתונים Rust ולהדגיש את העברת GTK. מסך אחד עם פריסה, מחוות ומנויים לסצנות, ולהעביר את הפעולות של מערכת GTK דרך הממשק.

### אובייקטים GTK ו- Rust - ביקורות

הליבה של התחום ניתן להשתמש מחדש Rust . בנפרד פריטים gtk4 מבני Rust ולבנות חדש UI מהנתונים.

`composition.rs`

```rust
use ffcrate::{Node, view};

fn order_row(title: &str, urgent: bool) -> Node {
    view! {
        <Row class="items-center gap-2">
            <Text text={title}/>
            {if urgent { <Text text="Urgent"/> }}
        </Row>
    }
}
```

**בדיקת השינויים**

תיקון יחיד נותן את אותם מפתחות וטקסט קו.

### Rc, glib::clone ומנויים

אל תעבירו את נקודות ה- GTK לעץ. השתמש ב-Switch ואת האות בגבול המארח Rust, להסיר את החיבור כאשר סגור.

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

משנה את המודל המקורי לאחר סגירת ובדוק ללא קריאה.

[תיעוד הדוגמה](/he/libraries/hooks/#api)

## בדקו את התוצאה

בדוק סדר מיקוד, דרדר ו Drop, סגרו את הדו-שיח, ועדכונים את הנתונים לאחר החזרה.

## במה FFCrate תומך

עבור Native Linux, השתמש בפיילוט קיים.הדפדפן ומארחים מקומיים יכולים להיות התאספו מסצינה משותפת.

[תיעוד FFCrate](/he/libraries/core/) · [מקור ראשוני](https://gtk-rs.org/gtk4-rs/stable/latest/docs/gtk4/)
