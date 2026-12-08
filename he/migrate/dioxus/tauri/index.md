# FFCrate

API וסטנדרטים צריכים מתאם

113,498 GitHub - כוכבי Tauri ב 2026-12-04. [מקור אינדיקטור](https://github.com/tauri-apps/tauri)

## מיפוי ממשקים

| בטיוטה המקורית | FFCrate |
| --- | --- |
| `invoke, command, tauri::State` | צוות ושירותים ברורים |
| `WebviewWindow, capabilities` | `WindowSpec, ffcrate-webview, system Request` |

## הסבת התכונה

בנפרד את החלון, הייעוד, המקור, ואת המטפלים הנתיבים לעזוב דף מבודד למערכת WebView וליצור פרוטוקול הודעות גרסה.

### Invoke, Team Types and State

שמור על קבוצה צרה של הודעות מותרות.הטמעת Rust שירותים מהמארח, ובדוק את הסידוריות של WebView בגבול.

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

מחזירה תשלום שרירותי וביצוע קבוע.

### חלונות וממשקי מערכת

פתח את המסך עם עץ Rust מוכן במארח UI. עבור שאר WebView, להגדיר זכויות והודעות על ידי מקור.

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

בדוק את הבקשה לפעולה לא ידועה ואת החלון ללא יכולת הנדרשת.

## בדקו את התוצאה

בדוק עבור מקורות אסורים, פיקוד לא ידוע, לסגור את WebView כאשר אתה מבקש זאת באופן פעיל.

## במה FFCrate תומך

יכולות טאירי ושימוש ב-ABI אינן מיובאות. Windows לבנות WebView2 זקוקות לסביבה מערכתית תומכת.

[תיעוד FFCrate](/he/api/#ffcrate-webview) · [מקור ראשוני](https://v2.tauri.app/concept/architecture/)
