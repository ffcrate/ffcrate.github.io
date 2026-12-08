# כתובת: FFCrate

API וסטנדרטים - כיסוי חלקי

## מיפוי ממשקים

| בטיוטה המקורית | FFCrate |
| --- | --- |
| `URLSession.data(for:), URLRequest` | נמל HTTP ותוצאה |
| `background session, downloadTask, resumeData` | ffcrate-transfer, עוקץ ועיתון |

## הסבת התכונה

שמור את תצורת ה-URLSession, נציג וזיהוי רקע כחלק ממארחת Apple. עבור האפליקציה, זרם ל- ffcrate-transfer, השאירו בקשות לשרת לתאים ייעודיים.

### כתובת: URLRequest and HTTP Statuses

קח את הזמן והנציג עיבוד מתוך UI עבור שיטות כלליות, לשמור על תחבורה Native מאחורי החוזה.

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

לעומת הפניה, 304 ושגיאה רשתית.

### קבצים, ETags and Recovery

כדי להוריד לאחר ההשעיה, השתמש בגיבוי של מערכת ההפעלה נתמכת לפני העברת הבעלות, לפרסם את הקובץ לאחר בדיקה.

`staged_file.rs`

```rust
use std::{fs, io, path::Path};

fn validate_and_publish(
    staged: &Path,
    destination: &Path,
    verify: impl FnOnce(&Path) -> io::Result<()>,
) -> io::Result<()> {
    verify(staged)?;
    fs::File::open(staged)?.sync_all()?;
    fs::rename(staged, destination)
}
```

**בדיקת השינויים**

לעצור את היישום ולבדוק את התוצאה לאחר שחזר.

## בדקו את התוצאה

בדוק את העבודה שלאחר הצטברות, נציג מחדש הכחשה כאשר החל מחדש, ותגובה ל-ETag החדש.

## במה FFCrate תומך

FFCrate מכסה את התסריט להורדה HTTP HTTP קובצי Cookie/auth ונציגי ישיבות מותאמים אישית מאוחסנים מאחורי הגשר.

[תיעוד FFCrate](/he/api/#ffcrate-transfer) · [מקור ראשוני](https://developer.apple.com/documentation/foundation/urlsession)
