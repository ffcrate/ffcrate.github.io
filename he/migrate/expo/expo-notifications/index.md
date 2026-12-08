# FFCrate

ארכיון תגיות: Partial Cover

10,185,132 npm) הורדות של Expo-notifications עבור 2026-11-26 - 2026-12-02. [מקור אינדיקטור](https://api.npmjs.org/downloads/point/2026-11-26:2026-12-02/expo-notifications)

## מיפוי ממשקים

| בטיוטה המקורית | FFCrate |
| --- | --- |
| `requestPermissionsAsync, Android channels` | ffcrate-notifications, הרשאות מארחות |
| `notification response, data.url` | קישורים והודעות מאומתות |

## הסבת התכונה

התאמת הודעות מקומיות, מנויים, קטגוריות פעולה, וקווים מתשלום.עבור משלוח מרחוק, בחר כל מנצח של המארח ועדכן את אסימוני השרת.

### הצעות וערוצים

קישור לערוץ, הרשאות, ואופטימיזציה של עיבוד עבור מערכת ההפעלה הספציפית. בדוק את רשומות הפלטפורמה של המניפסטו.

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

על התקנה נקייה, לדחות את ההחלטה, ולאחר מכן לבדוק את החזרה.

### הודעה פתוחה ותשלום

המרת תשלום לפעולה דומיין. בדוק את ההגדרות לפני היישום והתהליך בבת אחת בהתחלת הקר.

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

Re-delivery אותו אירוע ובדוק ללא שכפול.

## בדקו את התוצאה

בדוק את ההחלטה, עדכון אסימונים, לחץ לאחר התחלה קרה ודכא כפול.

## במה FFCrate תומך

שירות Push Service וקבלתו API אינם חלק מ- FFCrate SDK .APNs ו- Web Push דורשים תצורה של שרת.

[תיעוד FFCrate](/he/api/#ffcrate-notifications) · [מקור ראשוני](https://docs.expo.dev/versions/latest/sdk/notifications/)
