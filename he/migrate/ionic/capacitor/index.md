# FFCrate

UI-tulkit - צריך מתאם

17215 כוכבי GitHub ב 2026-12-04. [מקור אינדיקטור](https://github.com/ionic-team/capacitor)

## מיפוי ממשקים

| בטיוטה המקורית | FFCrate |
| --- | --- |
| `registerPlugin, Plugins, requestPermissions` | מודול מערכת ההפעלה, בקשה / REply |
| `addListener, capacitor.config, deep links` | `BuildProperties, host lifecycle, DeepLinks` |

## הסבת התכונה

להרכיב את התוספים עבור הרשאות, הודעות, קבצים ויכולות מערכת. עבור כל אחד, לבחור את חבילת FFCrate או גבול Native מטיפוס בקפדנות ולהגדיר את המתבטאות המארחת.

### Plugins, בקשות ו הרשאות

עבור כל תוסף, להגר את השיטה, הרשאות הנדרשות, והתנהגות ללא יישום.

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

קורא את השיטה במכשיר הנתמך והאינטרנט.

### סודיות, פעילות ואירועים

קישור למנוי לחלון או לתהליך ולאירוע המוביל לפקד דומיין. בדוק את הקישור העמוק של הקור-סטארט.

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

מספק הודעה אחת בהתחלה קרה וחמימה.

## בדקו את התוצאה

הרשאת Replay הכחישה, חוסר יכולת, חזרה לקדמת הבמה ולקשר עמוק היסטורי.

## במה FFCrate תומך

תוסף Capacitor וגשר WebView אינם מופעלים ב FFCrate.

[תיעוד FFCrate](/he/api/#ffcrate-system) · [מקור ראשוני](https://capacitorjs.com/docs)
