# FFCrate

הספרייה צריכה מתאם

1,778 GitHub - כוכבי מראה GLib ב-2026-12-04. [מקור אינדיקטור](https://github.com/GNOME/glib)

## מיפוי ממשקים

| בטיוטה המקורית | FFCrate |
| --- | --- |
| `GObject properties, signal, notify` | תמונה ו- StoreSignal |
| `MainContext, idle_add, GTask` | צוות ויצירה |

## הסבת התכונה

להעביר את האות שלך, MainContext ו- GSource Timers למחזור החיים של הבעלים. Snapshot.

### נכסים, מידע ומודל

נתונים נפרדים של בעלות GLib. Native Fiter משדרים את התמונה כאשר אתה רוצה להודיע, ניקוי שובר את הקשר.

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

בדוק את הקריאה הראשונית וההסרה של המאזינים.

[תיעוד הדוגמה](/he/libraries/hooks/#api)

### מחזור בסיסי ומשימות רקע

שמור את מחזור GLib למארח הישן אם הוא עדיין משרת את פני השטח. להעביר משימות בקנה מידה גדול עם מזהה נשלל.

`worklets.rs`

```rust
use ffcrate::{ActionKind, Node, component, hooks::Scope, view};

// Register the worker implementation under this ID in the host.
const PROGRAM: u64 = 39_202;

#[component]
fn calculate(cx: &mut Scope<'_>) -> Node {
    let status = use_state(|| "Idle".to_owned());
    let worker = use_worklet(PROGRAM);
    let run = on_press(|event| {
        status.set(event, "Running".to_owned());
        worker.spawn(event);
        worker.run(event, "48");
    });
    let cancel = on_press(|event| worker.cancel(event));
    cx.on_worklet(&worker, |event| match event.action.kind {
        ActionKind::WorkletProgress
        | ActionKind::WorkletSucceeded
        | ActionKind::WorkletFailed => status.set(event, event.action.value.clone()),
        ActionKind::WorkletCancelled => status.set(event, "Cancelled".to_owned()),
        _ => {}
    });
    view! {
        <View class="gap-2">
            <Text text={status.get()} />
            <Row class="gap-2">
                <Button action={run} label="Calculate" />
                <Button action={cancel} label="Cancel" />
            </Row>
        </View>
    }
}
```

**בדיקת השינויים**

השלים את החלון במהלך המשימה ולבדוק את הניקיון.

[תיעוד הדוגמה](/he/libraries/hooks/#api)

## בדקו את התוצאה

בדוק עבור ביטול GTask, מחיקה בזמן ולא להתקשר לאחר הסגירה.

## במה FFCrate תומך

מחזור GLib הראשי נשאר המארח GTK. FFCrate מבוסס על מחזורי מערכת ההפעלה שלו.

[תיעוד FFCrate](/he/libraries/worklets/) · [מקור ראשוני](https://docs.gtk.org/glib/)
