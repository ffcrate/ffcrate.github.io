# Alamofire - FFCrate

הספרייה צריכה מתאם

42,396 GitHub כוכבים ב 2026-12-04. [מקור אינדיקטור](https://github.com/Alamofire/Alamofire)

## מיפוי ממשקים

| בטיוטה המקורית | FFCrate |
| --- | --- |
| `AF.request, validate, responseDecodable` | נמל HTTP אימות סטטוס |
| `RequestInterceptor, RetryPolicy, cancel` | מדיניות מפורשת של חזרה וזיהוי |

## הסבת התכונה

להעביר את הבונים המבוקשים, אימות תגובה, retry ו token להסתגל לממשק שירות HTTP. עבור הורדות חד-משמעיות, השתמש ffcrate-transfer, המקשר את ביטול הבעלים.

### בקשות, אימות וניתוק

לזהות את הדרך שבה אתה מקודמת פרמטרים, ראשים, JSON DTO והתנהגות סטטוס. עבור תעבורת Apple מאוחסנים, להפוך מתאם צר.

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

בדוק 201, 401 וגוף עטופ.

### Interceptor, מתאם וביטול

אישור נפרד מבקשת ביטול והגנה על המודל מאירוע מאוחר נבדק בנפרד.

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

פתח הזמנה נוספת בעת עדכון הסימון.

## בדקו את התוצאה

בדוק 401 / 429 קודים, שני פעולות רעננות מקבילים, התקדמות ושיחות מיושנות.

## במה FFCrate תומך

בקשות Interceptor וסידוריות נשאר היישום API או Apple Bundle.

[תיעוד FFCrate](/he/api/#ffcrate-http) · [מקור ראשוני](https://alamofire.github.io/Alamofire/)
