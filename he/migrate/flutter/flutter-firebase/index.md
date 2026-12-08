# FlutterFire / Firebase FFCrate

SDK צריך מתאם

9282 כוכבי GitHub ב 2026-12-04. [מקור אינדיקטור](https://github.com/firebase/flutterfire)

## מיפוי ממשקים

| בטיוטה המקורית | FFCrate |
| --- | --- |
| `FirebaseAuth, authStateChanges` | נמל אישור ודימוי חיצוני |
| `FirebaseFirestore, FirebaseStorage, rules` | חזרה או מתאם שירות |

## הסבת התכונה

בנפרד Firebase Auth, Firehouse, אחסון, Analytics, ו- Messaging. Save Cloud חוזים לשירותים ולתאים.הזיז כל תת-שירות ונתונים באופן עצמאי.

### מפגש כניסה והתחדשות

שמור את הספק והסכם Check/refresh.נמל UI אינו משנה את אישור השירות.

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

בדוק את הסימון הפוגג ועדכן את שני המשקיפים.

[תיעוד הדוגמה](/he/libraries/hooks/#api)

### Firehouse, Storage and Backend

כללים, עסקאות, SDK אירועים והגנה על נתונים נשמרים כדרישות בדיקה נפרדות.

`http_client.rs`

```rust
use std::{collections::BTreeMap, time::Duration};

struct Request {
    method: &'static str,
    path: String,
    headers: BTreeMap<&'static str, String>,
    body: Vec<u8>,
    timeout: Duration,
}

struct Response {
    status: u16,
    body: Vec<u8>,
}

#[derive(Debug, PartialEq, Eq)]
enum Error {
    Transport(String),
    Status(u16),
}

// Supply an OS or browser adapter with your request/response semantics.
trait Http {
    fn send(&self, request: Request) -> Result<Response, String>;
}

fn load_order(http: &dyn Http, id: u64, token: &str) -> Result<Vec<u8>, Error> {
    let response = http
        .send(Request {
            method: "GET",
            path: format!("/api/orders/{id}"),
            headers: BTreeMap::from([
                ("accept", "application/json".to_owned()),
                ("authorization", format!("Bearer {token}")),
            ]),
            body: Vec::new(),
            timeout: Duration::from_secs(8),
        })
        .map_err(Error::Transport)?;
    match response.status {
        200..=299 => Ok(response.body),
        status => Err(Error::Status(status)),
    }
}
```

**בדיקת השינויים**

לבדוק את הכישלון, לכתוב קונפליקט, ואת השקיפות התפשט.

## בדקו את התוצאה

בדוק את האסימון לאחר הפעלה מחדש, תת-המתח ברקע, לדחוף הרשאות ואת כללי האבטחה על פרויקט הניסוי.

## במה FFCrate תומך

אין בסיס Firebase ייעודי SDK ב FFCrate, ותמיכה בשירות מסוים תלויה בממשק הרשמי שלה.

[תיעוד FFCrate](/he/api/#ffcrate-auth-session) · [מקור ראשוני](https://firebase.google.com/docs/flutter/setup)
