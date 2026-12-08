# CommunityToolkit.Mvm / Maui FFCrate

הספרייה צריכה מתאם

3,777 GitHub - CommunityToolkit.Mvvm כוכבים ב-2026-1204. [מקור אינדיקטור](https://github.com/CommunityToolkit/dotnet)

## מיפוי ממשקים

| בטיוטה המקורית | FFCrate |
| --- | --- |
| `ObservableObject, RelayCommand` | להפחית ולאפשר |
| `WeakReferenceMessenger, ObservableValidator` | תמונה, היקף וניקוי מפורש |

## הסבת התכונה

Invent RelayCommand, ObservableProperty, שליח, התנהגויות, הרחבות פלטפורמה.הזיז פקודות לפעולה, תכונות למדינה מכוונת, ומנויים כדי לנקות את הוורידים.

### חובה ושחקנים

לבטא את הסטטר שנוצר כ- Rust, CanExecute מהמודל.קרא את פקודת מזהה הפעולה.

`reducer.rs`

```rust
use ffcrate::{Action, ActionKind, Model, Node, Scene, View, WindowCommand, view};

const ADD: u64 = 10;
const RESET: u64 = 11;
struct Counter;

impl Scene for Counter {
    fn view(&self, model: &Model, _: &View) -> Node {
        let count = model.get("count").parse::<u32>().unwrap_or_default();
        view! {
            <View class="p-6 gap-4 bg-canvas">
                <Text class="text-2xl text-primary" text={format!("Count {count}")} />
                <Button action={ADD} label="Add" />
                <Button action={RESET} label="Reset" />
            </View>
        }
    }

    fn update(&self, model: &mut Model, action: &Action, _: &mut Vec<WindowCommand>) {
        let current = model.get("count").parse::<u32>().unwrap_or_default();
        let next = match (action.kind, action.id) {
            (ActionKind::Press, ADD) => current.saturating_add(1),
            (ActionKind::Press, RESET) => 0,
            _ => return,
        };
        model.set("count", next.to_string());
    }
}
```

**בדיקת השינויים**

לבדוק את הפעולה לפני ואחרי השינוי.

### Messenger, אימות ו-DI

דילול את אירועי האוטובוס והמשיך לצלם את הטופס שגיאות ליד השדות ולאפסה בעת עריכה.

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

סוגר את מקבל האירוע וחוזר על הפרסום.

[תיעוד הדוגמה](/he/libraries/hooks/#api)

## בדקו את התוצאה

בדוק את CanExecute, לבטל את הפקודה Async, מנויי מחזור חיים, ולשמור להתמקד לאחר המעבר.

## במה FFCrate תומך

גנרטורים ו- XAML לא לרוץ בתוך Rust.

[תיעוד FFCrate](/he/libraries/hooks/) · [מקור ראשוני](https://learn.microsoft.com/en-us/dotnet/communitytoolkit/)
