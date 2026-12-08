# FFCrate

ארכיון תגיות: Partial Cover

50,805 GitHub כוכבים 2026-12-04. [מקור אינדיקטור](https://github.com/TanStack/query)

## מיפוי ממשקים

| בטיוטה המקורית | FFCrate |
| --- | --- |
| `queryKey, queryFn, enabled` | סוג מפתח ובקשת זיהוי |
| `staleTime, gcTime, initialData` | תקציב מזומנים וחידוש מדיניות |
| `useMutation, onMutate, invalidateQueries` | פעולה, רולבק תמונה, כתובת רענון |
| `QueryClientProvider, HydrationBoundary` | חנות, מנוי, תמונת השרת |

## הסבת התכונה

שמרו את מפתחות השאילתות ואת הכללים להתיישנות נתונים. הגדירו מצבים נפרדים להמתנה ולכשל ובחרו אילו שינויים יכולים להמתין בלי רשת.

### מפתח וביצוע הבקשה

The view consumes one pending, failed or ready result for the active order. Keep query keys, freshness and cancellation in the caller.

```tsx
import type { UseQueryResult } from "@tanstack/react-query";

export function Order({ result }: { result: UseQueryResult<{ title: string }> }) {
  if (result.isPending) return <p>Loading order…</p>;
  if (result.isError) return <p>{result.error.message}</p>;
  return <h1>{result.data.title}</h1>;
}
```

`order_result.rs`

```rust
use ffcrate::{Node, view};

fn order(result: Option<Result<&str, &str>>) -> Node {
    match result {
        None => view! { <Text text="Loading order…"/> },
        Some(Err(message)) => view! { <Text text={message}/> },
        Some(Ok(title)) => view! { <Heading level={1} text={title}/> },
    }
}
```

**בדיקת השינויים**

Feed the same pending, failed and ready results to both views and compare their text.

### מזומנים, staleTime ו- GC

הגדר זמן אחסון בנפרד.זיכרון Cache מגביל את הזיכרון. Timestamps, עדכון רקע ושכפול ליישם סביב זה.

`memory_cache.rs`

```rust
#[cfg(feature = "cache")]
use ffcrate::cache::{Limits, MemoryCache};

#[cfg(feature = "cache")]
fn thumbnail(
    cache: &mut MemoryCache<Vec<u8>>,
    key: &str,
    load: impl FnOnce() -> Vec<u8>,
) -> Vec<u8> {
    if let Some(bytes) = cache.get(key) {
        return bytes.clone();
    }
    let bytes = load();
    let _ = cache.insert(key.to_owned(), bytes.clone(), bytes.len() as u64);
    bytes
}

#[cfg(feature = "cache")]
fn thumbnails() -> MemoryCache<Vec<u8>> {
    MemoryCache::new(Limits {
        max_total_bytes: Some(32 * 1024 * 1024),
        ..Limits::default()
    })
}
```

**בדיקת השינויים**

Simulate הקלטה חדשה, רוטט ועקירה על הגבול.

### מוטציות ומוגבלות

תאר את הכתם האופטימי, הגיבוי שלו, ואת המפתחות שנפגעו. השתמש רצף או idempotency בשרת לשינויים מקבילים.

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

Return 409 במהלך העדכון האופטימי ולהשוות את שחזור הרשימה.

### מנוי ותמונה ראשונה

התחברו לתצלום מפתח יחיד, והשרת ממלא רק בנתונים מאובטחים מראש. השתמש באירוע המארח כדי לרענן בעת החזרה.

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

ה-SSR והתוצאה הראשונה של הלקוח הם אותו הדבר, המנוי נמחק על עזיבתו.

[תיעוד הדוגמה](/he/libraries/hooks/#api)

## בדקו את התוצאה

פתחו שני צרכנים לשאילתה אחת. בדקו שימוש חוזר, ביטול ומינוי חוזר. נתקו את הרשת בזמן שינוי ובדקו ניסיון חוזר או שחזור.

## במה FFCrate תומך

FFCrate מספק מטמון משאבים ומצב רשת. האפליקציה אחראית למניעת כפילות בשאילתות, לפסילת מטמון, לניסיונות חוזרים ולשחזור שינויים אופטימיים.

[תיעוד FFCrate](/he/api/#ffcrate-cache) · [מקור ראשוני](https://tanstack.com/query/latest/docs/framework/react/overview)
