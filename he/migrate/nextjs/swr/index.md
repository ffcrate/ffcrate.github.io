# FFCrate

ארכיון תגיות: Partial Cover

32,492 GitHub כוכבים ב 2026-12-04. [מקור אינדיקטור](https://github.com/vercel/swr)

## מיפוי ממשקים

| בטיוטה המקורית | FFCrate |
| --- | --- |
| `useSWR, key, fetcher` | בקשה מזהה ומקור נבחר |
| `fallbackData, mutate, revalidateOnFocus` | תמונה מקור, נמל נתונים ותגובה |

## הסבת התכונה

קח את מפתח ה- cache ו- Bringer, סימן אימות על מיקוד / חיבור ו mutate. תן צמיד נורה עם TTL ואת השגיאה הנוכחית. שמור את הערך הקודם אופטימי.

### המפתח והתוצאה המתמדת

לחדד את המפתח להחלפה ללא פקודה.חסוך פענוח וסינון התגובה על ידי המזה הנוכחי.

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

Switch את המפתח להשלמת ולבדוק את הכניסה האחרונה.

### Revalidate, mutate and FirstData

Cache, טריות ותגובה ממוקדת הן פתרונות נפרדים, לאסוף את ה- SSR הראשון של אותו מידע.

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

Mutation והתמקדות לאחר מכן לא להחזיר את המשמעות הישנה.

[תיעוד הדוגמה](/he/libraries/hooks/#api)

## בדקו את התוצאה

השוואת שיחות משני מנויים, הכרטיסיה חוזרת, שגיאה לא מקוונת ו-Oפטיים רולבק.

## במה FFCrate תומך

משלוח SWR ו- mutate cache הקצאות אינם נכללים ב- FFCrate .

[תיעוד FFCrate](/he/libraries/hooks/) · [מקור ראשוני](https://swr.vercel.app/docs/getting-started)
