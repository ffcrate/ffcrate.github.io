# אקסוינטק מאובטח - FFCrate

ארכיון תגיות: Partial Cover

12,116,240 npm - הורדות בחנות מאובטחת עבור 2026-11 - 2026-1202 - [מקור אינדיקטור](https://api.npmjs.org/downloads/point/2026-11-26:2026-12-02/expo-secure-store)

## מיפוי ממשקים

| בטיוטה המקורית | FFCrate |
| --- | --- |
| `setItemAsync, requireAuthentication` | ffcrate-secrets ואישור מקומי |
| `keychainService, access groups, backup` | מיקום בתוך מתקן אחסון מורשה |

## הסבת התכונה

העבר את השמות הלוגיים ואת המגבלות העיקריות ל- ffcrate-secrets . עבור ערכים ישנים יותר, לארגן הגירה חד-משמעית בגרסה שיש לה אותה גישה ל- Keychain או Keyhouse.

### מדיניות המפתחות והגישה

Match Namespace, מפתח ומארח. Check for System Premium זמינות ואישור החוזה.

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

בדוק עבור קמרון בלתי נגיש, ביטול ביומטריס, והסרת מפתח.

### מעבר בין גירסאות אחסון מפתח / Keychain /key

הייצוא רק את הגרסה ואת סימן הסטטוס. להעביר את הסודות דרך API הפנימי באפליקציית עם גישה נכונה או לבקש כניסה מחדש.

`versioned_import.rs`

```rust
use std::collections::BTreeMap;

#[derive(Default, Debug, PartialEq, Eq)]
struct Preferences {
    compact: bool,
    limit: u32,
}

fn read_export(fields: &BTreeMap<String, String>) -> Result<Preferences, &'static str> {
    if fields.get("version").map(String::as_str) != Some("1") {
        return Err("unsupported export version");
    }
    Ok(Preferences {
        compact: fields
            .get("compact")
            .ok_or("missing compact")?
            .parse()
            .map_err(|_| "invalid compact flag")?,
        limit: fields
            .get("limit")
            .ok_or("missing limit")?
            .parse()
            .map_err(|_| "invalid page limit")?,
    })
}
```

**בדיקת השינויים**

לבדוק את השדרוג עם הפגישה שנשמרה והסירוב עם מפתח לא זמין.

## בדקו את התוצאה

בדוק כדי להתקין מחדש, לעדכן, לשנות ביומטריות ולא לייצא סודות לאחסון קונבנציונלי.

## במה FFCrate תומך

קבוצות Keychain ו- Android Alias תלויים בזהות האפליקציה.הדפדפן אינו מבטיח את אותו מודל אבטחה.

[תיעוד FFCrate](/he/api/#ffcrate-secrets) · [מקור ראשוני](https://docs.expo.dev/versions/latest/sdk/securestore/)
