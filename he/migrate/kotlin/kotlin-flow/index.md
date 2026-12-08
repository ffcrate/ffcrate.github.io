# Kotlin Coroutines / Flow FFCrate

הספרייה צריכה מתאם

13822 כוכבי GitHub ב 2026-12-04. [מקור אינדיקטור](https://github.com/Kotlin/kotlinx.coroutines)

## מיפוי ממשקים

| בטיוטה המקורית | FFCrate |
| --- | --- |
| `StateFlow, SharedFlow, collectAsState` | use_sync_external_store ו- StoreSignal |
| `flatMapLatest, combine, debounce` | דף הבית, צילום, Worklet |

## הסבת התכונה

Disa להרכיב את המדינהFlow /SharedFlow ו-buffer, שבו כדי לבטל את עיבוד ההיקף של קורטסטין. תן למדינה מנויים כתמונה, להפעיל פעולות ארוכות טווח ב Worklet או שירות מארח.

### המדינה - המדינה ואוספת כמדינה

לקבוע אם לזרם יש ערך נוכחי או רק אירועים. צור תמונה ראשונית ולא תתואר כאשר אתה עוזב.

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

בדוק את המנוי לפני ואחרי הפליטה הראשונה.

[תיעוד הדוגמה](/he/libraries/hooks/#api)

### שינויים וביטולים

במקום להעביר באופן אוטומטי את המקור, ציין מזהה פעיל. השתמש בנתונים בבעלות ותוצאות אישיות כדי לחשב.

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

Discard את התוצאה הקודמת, גם במקרה של טעות במשלוח ביטול.

## בדקו את התוצאה

בדוק עבור conflation, אות replay, ביטול על טיפול ושגיאה משלוח על UI.

## במה FFCrate תומך

בחירתו של שולח, דיכוי וביטול מבני הם באחריותו של המתאם.

[תיעוד FFCrate](/he/libraries/worklets/) · [מקור ראשוני](https://kotlinlang.org/docs/flow.html)
