# FFCrate

הספרייה צריכה מתאם

33,311 כוכבי GitHub ב 2026-12-04. [מקור אינדיקטור](https://github.com/AFNetworking/AFNetworking)

## מיפוי ממשקים

| בטיוטה המקורית | FFCrate |
| --- | --- |
| `AFHTTPSessionManager, AFJSONResponseSerializer` | נמל HTTP ותוצאה |
| `downloadTask, NSProgress, cancel` | FFCrate העברה, סטינג, זהות |

## הסבת התכונה

שמור חוזים NSURLSSsion וסידורי תגובה בזמן שאתה מעביר את המסך, לקחת זמן החוצה, לחזור על שגיאות בשירות, לחבר ffcrate-transfer עבור הורדות גדולות.

### מנהל ישיבות וסידוריות

הזיז בסיס כללים וסידוריות, לשתף מעמדות וטעויות בתפקודים של הלקוח Rust.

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

השווה 200, 404 ו-Intתואמים את התוכן-Type.

### ביטול, התקדמות וקבצים

שמור על ההתקדמות בנפרד מן הדרך הסופית.בדוק את הנתונים לפני פרסום, הקפדה ברורה על המדיניות שלך בעת ביטול.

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

מבטל את ההורדה ב-50%, ובדוק כי הקובץ הישן הוא שלם.

## בדקו את התוצאה

השוואת בקשה כאשר הבקר סגור והפעלה מחדש עם קובץ שהוריד חלקית.

## במה FFCrate תומך

הפרויקט הוא ארכיון, כאשר הגירה ללוגיקה של תחבורה, להתמקד בחייב המערכת הנתמכת.

[תיעוד FFCrate](/he/api/#ffcrate-http) · [מקור ראשוני](https://github.com/AFNetworking/AFNetworking)
