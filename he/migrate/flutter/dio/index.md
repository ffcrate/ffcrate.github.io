# FFCrate

הספרייה צריכה מתאם

12,844 כוכבי GitHub ב-2026-12-04. [מקור אינדיקטור](https://github.com/cfug/dio)

## מיפוי ממשקים

| בטיוטה המקורית | FFCrate |
| --- | --- |
| `Dio, BaseOptions, Interceptors` | HTTP Port and Rust Middleware Policy |
| `CancelToken, onReceiveProgress` | ביטול תחבורה, זיהוי ואירועי התקדמות |

## הסבת התכונה

שמור מדיניות אישור, זמן, retry, יירוטים וביטול יישומים משותפים HtpClient. עבור קבצים גדולים יותר, השתמש ffcrate-transfer עם אימות SHA-256.

### בסיסים, ראשים ומתווכים

שים את כתובת הבסיס ואת מנהל האתר לתוך מתאם הלקוח, עיבוד סטטוס לתוך תוצאה, לאשר שיטה ותמיכה ראש עבור כל מארח.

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

השווה 2xx, זמן ו- 401 עם תחבורה קבועה.

### ביטול וקידמה

לבטל את ה- IO שבו ניתן.המודל בודק בנפרד את התעודה כך שתגובה מאוחרת אינה מעדכנת הזמנה נוספת.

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

להפסיק להוריד כאשר הם עוזבים ומספקים תגובה מאוחרת.

## בדקו את התוצאה

הפעל את הרענון בדיוק פעם אחת, זמן החוצה, לחזור על הבקשה, לשנות את הרשת ולבטל את ההעברה.

## במה FFCrate תומך

ה- ffcrate-http הנוכחי מתמקד בהורדת HTTPS ובמשפט מוגבל, אין HTTP API שלם עם צינורות לירוטטור.

[תיעוד FFCrate](/he/api/#ffcrate-http) · [מקור ראשוני](https://pub.dev/packages/dio)
