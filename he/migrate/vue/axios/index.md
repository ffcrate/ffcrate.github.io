# FFCrate

הספרייה צריכה מתאם

109,527 כוכבי GitHub ב 2026-12-04. [מקור אינדיקטור](https://github.com/axios/axios)

## מיפוי ממשקים

| בטיוטה המקורית | FFCrate |
| --- | --- |
| `axios.create, baseURL, params, timeout` | פורט היטפ, בקשה, תגובה |
| `axios.get<T>, AxiosError, validateStatus` | תוצאות <Dto, שגיאה> ובדיקה מפורשת של הסטטוס |
| `interceptors.request/response, refresh` | Htp מתאם ו הקלד שירות |
| `AbortController, signal, CancelToken` | ביטול הבקשה + מזהה |
| `onDownloadProgress, responseType: blob` | ffcrate-transfer , בדיקת קידוד ושלמות |

## הסבת התכונה

שמור את כתובות הבסיס, ברירת מחדל, ביטולים, ותאיומי תגובה בנפרד HTTP מבוסס דפדפן והורדת קבצים, להגדיר מדיניות DTO וטעייה בנפרד מן הסצנה.

### העתק, כתובת URL ו Headers

להעביר את הגדרות המקרה לתאים. לרשום את כללי הסידור של השאילתה ואת כתובת הבסיס. ffcrate-http מספק אתחול המערכת ואת טווח, API שרירותי דורש מתאם תחבורה.

**Исходная интеграция**

```typescript
import axios from "axios";

const api = axios.create({
  baseURL: "https://orders.example/api",
  timeout: 8000,
  headers: { Accept: "application/json" },
});

export async function loadOrder(id: number, token: string, signal?: AbortSignal) {
  const { data } = await api.get<{ id: number; title: string }>("/orders/" + id, {
    headers: { Authorization: "Bearer " + token }, signal,
  });
  return data;
}
```

**API FFCrate для переноса**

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

למלא את כתובת ה-URL עם Unicode ומרחב, השוו את הסידוריות בשרת הלקוח והמבחן.

### סטטוס HTTP ו-Decoding

בדוק את החוזה אימות Status, לספק DTO לאחר decoding Bytes. Distinguish בין כשל תחבורה לבין מצב HTTP.

**בדיקת השינויים**

מצפה לתוצאות נפרדות עבור 200, 404, 422, זמן ושבר JSON.

### מתווכים, Auth and Repetition

הגדר הכנה מראש לפני שליחת, 401 עיבוד לאחר.עדכון הסימון לעשות על עדכון פעיל אחד עם חזרות מוגבלות.

`services.rs`

```rust
use ffcrate::{Node, hooks::Scope, view};
use std::rc::Rc;

struct WorkspaceName(&'static str);

fn workspace(cx: &mut Scope<'_>) -> Node {
    let label = cx
        .use_service::<WorkspaceName>()
        .map_or("Personal", |name| name.0);
    view! { <Text text={label} /> }
}

fn project(cx: &mut Scope<'_>) -> Node {
    cx.provide_services(
        |services| services.insert(Rc::new(WorkspaceName("Design"))),
        |cx| cx.child("workspace", workspace),
    )
}
```

**בדיקת השינויים**

לספק 2 401 תגובות בבת אחת ובדוק אחד רענון.

[תיעוד הדוגמה](/he/libraries/hooks/#api)

### ביטול ותגובה חיצונית

שלח את אות הביטול הנתמך לתחבורה.כאשר אתה מחזיר את התגובה, לעדכן את המודל רק עבור מזהה פעיל, כולל ענף השגיאה.

**Исходная интеграция**

```typescript
let current: AbortController | undefined;

export async function openOrder(id: number, token: string) {
  current?.abort();
  const controller = new AbortController();
  current = controller;
  const order = await loadOrder(id, token, controller.signal);
  if (current === controller) showOrder(order);
}
```

**API FFCrate для переноса**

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

משנה את הסדר ולספק את התשובה הקודמת לאחר ה-New.

### העלאת התקדמות ופרסום קבצים

הרשו ל-UI להירשם להתקדמות במפתח התפעולי, לבדוק את הגודל/hash של הקובץ המתואם לפני שהוחלפה, ולעבד את התגובה החלקית בנפרד.

**Исходная интеграция**

```typescript
const response = await api.get("/orders/1042/report.pdf", {
  responseType: "blob",
  onDownloadProgress: ({ loaded, total }) => renderProgress(loaded, total),
});
await publishReport(response.data);
```

**API FFCrate для переноса**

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

Interrupt את ההורדה, לשחזר, ולאחר מכן לבדוק כי הקובץ הישן נקרא לפני פרסום מוצלח.

## בדקו את התוצאה

השוואת בקשות לעוגיות ו-CorS, שגיאות רשת, בורט וחזרה אחרי 401.

## במה FFCrate תומך

ffcrate-http אין API משותף למקרי Axios וליירוטטורים.

[תיעוד FFCrate](/he/api/#ffcrate-http) · [מקור ראשוני](https://axios-http.com/docs/intro)
