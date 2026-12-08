# לקוח FFCrate

הספרייה צריכה מתאם

14,587 GitHub - Ktor כוכבים ב 2026-12-04. [מקור אינדיקטור](https://github.com/ktorio/ktor)

## מיפוי ממשקים

| בטיוטה המקורית | FFCrate |
| --- | --- |
| `HttpClient, defaultRequest, ContentNegotiation` | נמל HTTP ו- DTO Codec |
| `HttpRequestRetry, suspend, cancel` | בקשה מזהה, עיבוד מחדש וביטול |

## הסבת התכונה

לשמור על חוזה בקשה / אחריות, מנוע, תוכן, אישור, auth וביטול. עבור קבצים, להשתמש ffcrate-transfer . עבור APIs, להעביר את מתאם הרשת תחת חוזה או לעזוב את Ktor מחוץ KMP.

### HtpClient ו- Plugins

הגדר את ההיגיון של תוכן-Type, ראשים, ושעה עם מתאם.הזיז את קוד הלקוחות של בקשות ותשובות בנפרד.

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

לבדוק את ה-JSON, 403 והתקין Header.

### קורטינס, retry and תור

שמור את הכללים עבור חזרה על ידי שיטה והסיבה לכישלון, במיוחד עבור הקלטה, תגובה מיושנת לא צריך להחליף את הנוף.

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

חזור על ה-Timeout ובדוק ללא מוטציה כפולה.

## בדקו את התוצאה

בדוק את הטלרספוניה, קוריס, קובצי Cookie, לאחר 401 ושעה.

## במה FFCrate תומך

אין מקבילה נפוצה לצנרת התוסף ו- WebSocket API ב- ffcrate-http.

[תיעוד FFCrate](/he/api/#ffcrate-http) · [מקור ראשוני](https://ktor.io/docs/client-create-new-application.html)
