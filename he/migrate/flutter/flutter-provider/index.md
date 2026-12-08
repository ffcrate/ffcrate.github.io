# FFCrate

ניתן להעביר ספרייה

5,248 כוכבי GitHub ב 2026-12-04. [מקור אינדיקטור](https://github.com/rrousselGit/provider)

## מיפוי ממשקים

| בטיוטה המקורית | FFCrate |
| --- | --- |
| `Provider, MultiProvider, context.read` | שירותים וקונטקסט |
| `ChangeNotifier, notifyListeners, Selector` | `StoreSignal, use_sync_external_store` |

## הסבת התכונה

בחר את הבעלים של הנתונים ואת החיים של כל ספק שירותי העברה על ידי שירותים, נתונים באמצעות תמונות ו use_sync_external_store, לשים את הערכים מחושבים בסלקטורים.

### תלות וירושה

התלויים והאזורים של חייהם. משמעויות שינוי עץ, רואים דרך קונטקסט או תמונה חיצונית.

`services.rs`

```rust
use ffcrate::{Node, hooks::Scope, view};
use std::rc::Rc;

struct WorkspaceName(&'static str);

fn workspace(cx: &mut Scope<'_>) -> Node {
    let label = cx
        .use_service::<WorkspaceName>()
        .map_or("Personal", |name| name.0);
    view! { <Text text={label} /> }
}

fn project(cx: &mut Scope<'_>) -> Node {
    cx.provide_services(
        |services| services.insert(Rc::new(WorkspaceName("Design"))),
        |cx| cx.child("workspace", workspace),
    )
}
```

**בדיקת השינויים**

משנה ספק אחד מתחת לעץ הבצק.

[תיעוד הדוגמה](/he/libraries/hooks/#api)

### שינוי וצרכן

הכינו יריה בלתי-מוגדרת לפני שיודיעו ולא תכתבו ממעגל החיים.בחר מעביר את הקרנה של השדות הרצויים.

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

Update The Value Off-by ו-

[תיעוד הדוגמה](/he/libraries/hooks/#api)

## בדקו את התוצאה

בדוק כדי ליצור מקרה אחד על ההיקף הרצוי, שני מנויים עצמאיים, ולנקות את המאזינים לאחר הסגירה.

## במה FFCrate תומך

הסימנטים של שיקום תורשתי הם שונים: שמור על ההתנהגות הרצויה ומדד עדכונים במקום.

[תיעוד FFCrate](/he/libraries/hooks/) · [מקור ראשוני](https://pub.dev/packages/provider)
