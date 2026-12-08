# לקוח אפולו FFCrate

ארכיון תגיות: Partial Cover

19781 כוכבי GitHub ב 2026-12-04. [מקור אינדיקטור](https://github.com/apollographql/apollo-client)

## מיפוי ממשקים

| בטיוטה המקורית | FFCrate |
| --- | --- |
| `gql, useQuery, errorPolicy` | Port GraphQL, DTO ותוצאה |
| `InMemoryCache, typePolicies, fetchPolicy` | Entity Table and Scshot מנוי |

## הסבת התכונה

שמור פעולות GraphQL וחוזים שגיאה.מצא סוגPolicies, BringPolicy ו-אובייקט IDs. בצע שאילתות באמצעות התחבורה שלך ולהיכנס לשכבה נורמליזציה אם הלקוח תלוי בה.

### פעולות GraphQL וטעויות

השאירו שאילתות ומשתנים ב- API מתאם, והגוף של GraphQL מטופל כמידע וטעויות אפילו ב -200.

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

Return HTTP 200 עם שגיאות, ולאחר מכן נתונים חלקיים.

### מזומנים ונורמליזציה

שמרו מזהי עצמים יציבים וכללי מיזוג. מימשו במתאם פסילת מטמון ומינויים של GraphQL.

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

עדכון הישות שנמצאת בכרטיס ושני רשימות.

[תיעוד הדוגמה](/he/libraries/hooks/#api)

## בדקו את התוצאה

בדוק ישויות התייחסות, דמיון, אי-הסתה, וטעויות GraphQL על HTTP 200.

## במה FFCrate תומך

התכונה ffcrate-network GraphQL בודקת את הזמינות של נקודת הקצה.זה לא מספק לקוח דמוי אפולו, מטמון או מנויים.

[תיעוד FFCrate](/he/api/#ffcrate-network) · [מקור ראשוני](https://www.apollographql.com/docs/react/caching/overview)
