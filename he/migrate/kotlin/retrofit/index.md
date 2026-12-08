# FFCrate

הספרייה צריכה מתאם

43,945 GitHub - כוכבי רטרופיט ב 2026-12-04. [מקור אינדיקטור](https://github.com/lysine-dev/retrofit)

## מיפוי ממשקים

| בטיוטה המקורית | FFCrate |
| --- | --- |
| `@GET, @Path, Converter, OkHttp Interceptor` | נמל HTTP, DTO וראשים כלליים |
| `Call.cancel, enqueue, retryOnConnectionFailure` | ביטול התאמה וזיהוי ההשקה |

## הסבת התכונה

שמור חוזים חד-פעמיים, שדות בלתי ניתנים למניעה, הסדרות וקודי שגיאות.תרגם שיחות לממשק Rust של ה- FFDOC ולהשאיר את ההובלה למארח הקבוע עד שייושם API.

### חתימה, ממירים ומתווכים

שים פרמטרים, סוג תגובה ו Header להגדיר הפונקציה Rust. Leave Body עיבוד ממירים בגבול.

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

השווה פרמטר פרמטר, מעמד וטעייה מרתיעה.

### ביטול, חזור ושגיאה Call

אל תשנה את התנהגות המוטציות במהלך הזמן.תבטל את המפתח הפעיל, ובדוק מחדש את התגובה המאוחרת.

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

Simulate Timeout עם חזרה GET וביטול לפני התגובה.

## בדקו את התוצאה

השווה את הקריאה לאוות, לסימון רענון, רב-חלק, זמן תגובה וביטול בעת ניווט.

## במה FFCrate תומך

ממשקי API ו-HTTP HTTP מלאים עדיין לא נכללים ב- ffcrate-http.

[תיעוד FFCrate](/he/api/#ffcrate-http) · [מקור ראשוני](https://github.com/square/retrofit)
