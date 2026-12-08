# Microsoft Edge WebView2 FFCrate

SDK צריך מתאם

## מיפוי ממשקים

| בטיוטה המקורית | FFCrate |
| --- | --- |
| `CoreWebView2, Source, NavigationStarting` | `ffcrate-webview, allowlist origin` |
| `WebMessageReceived, PostWebMessageAsJson` | גשר WebView ו- Typed Payload |

## הסבת התכונה

העברה FFI ל- WebView2, מקור, תסריטים מוזרקים, ומסר schema לשכבת schema היישום. כאשר מוטבע FFCrate, מאפשר את התכונה המתאימה פלטפורמה.

### דפים ומקורות

בדוק את תצורה WebView2 וזמינות ב- Windows בנפרד לציין כתובות בתוקף בתוך הכרטיסיה.

`system_capability.rs`

```rust
use ffcrate::system::{Operation, Reply, Request, Status};

fn capabilities(action_id: u64) -> Request {
    Request::capabilities(action_id)
}

fn result(encoded: &str, operation: Operation) -> Result<bool, String> {
    let reply = Reply::decode(encoded).ok_or("Invalid host reply")?;
    if reply.status != Status::Ready {
        return Err(reply
            .message()
            .unwrap_or("Operation unavailable")
            .to_owned());
    }
    Ok(reply.supports(operation))
}
```

**בדיקת השינויים**

השווה את כתובת ההרשאה, הפניה לא ידועה וחוסר רכיב.

### הודעות וצוותים מקומיים

שמור את אימות המקור של ההודעה לפני הרתיעה, הוסף את הכישלון של הבקשה הלא ידועה למערך הפעולות המאופיינות.

`host_command.rs`

```rust
enum Command {
    OpenOrder(u64),
    Cancel,
}

fn decode(name: &str, payload: &str) -> Option<Command> {
    match name {
        "open-order" => Some(Command::OpenOrder(payload.parse().ok()?)),
        "cancel" if payload.is_empty() => Some(Command::Cancel),
        _ => None,
    }
}
```

**בדיקת השינויים**

מחקה את האירוע ממקורו של מישהו אחר ושולחת תגובה של צוות ל-UI.

## בדקו את התוצאה

בדוק את פרופיל המשתמש החדש, לאפשרות כתובת URL, פוסטים בין-אוריג'ין, ולא להתמודד עם זמן ריצה.

## במה FFCrate תומך

WebView2 משתמשת בסביבת המערכת ב- Windows .דפדפן מלא אינו נכלל ב- FFCrate בינארי.

[תיעוד FFCrate](/he/api/#ffcrate-webview) · [מקור ראשוני](https://learn.microsoft.com/en-us/microsoft-edge/webview2/)
