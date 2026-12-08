# חשיפה ל-FFCrate

ניתן להעביר ספרייה

2,826,838 npm) הורדה של Expo-auth-session עבור 2026-11-26 - 2026-12-02. [מקור אינדיקטור](https://api.npmjs.org/downloads/point/2026-11-26:2026-12-02/expo-auth-session)

## מיפוי ממשקים

| בטיוטה המקורית | FFCrate |
| --- | --- |
| `useAuthRequest, makeRedirectUri` | Sessions::begin, לקוח, כתובת URL רשומה |
| `promptAsync result, code verifier, redirect` | `Sessions::complete, Completion, exchange_form` |

## הסבת התכונה

התאמת callback והחלפת הקוד על ה backend הקיים, להגדיר הפניה URI, PKCE והמדינה ב ffcrate-auth-session, לרשום קישור עמוק וחזור מתמיד של תמונה אחת.

### דרישות הגדרות ודפדפן

הגדר את הפניה URI ו- OAuth הלקוח בנפרד עבור הפלטפורמה. הפעל את הפגישה הדפדפן כיכולת מערכת.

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

בדוק את כתובת ה-URL על מארחי היעד וביטול כניסה למשתמש.

### המדינה, PKCE ו- Cold Return

בדוק את המפגש הראשוני ואת תוחלת החיים, להחליף את הקוד בנפרד, ולשמור את ה-Callback המעובד כפי שכבר נצרך.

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

חזור על ה-Callback, השוו את המצב הלא נכון ואת זמן החיים הפוגע.

## בדקו את התוצאה

בדוק את ביטול, מצב לא נכון, החזרה על החזרה לאחר הפעלה מחדש ותיקון של הדפדפנים.

## במה FFCrate תומך

הספק וחילופי הקוד עבור הסימון נשארים תחת חוזה היישום.

[תיעוד FFCrate](/he/api/#ffcrate-auth-session) · [מקור ראשוני](https://docs.expo.dev/versions/latest/sdk/auth-session/)
