# FFCrate

ארכיון תגיות: Partial Cover

1,478 כוכבי GitHub ב 2026-12-04. [מקור אינדיקטור](https://github.com/megahertz/electron-log)

## מיפוי ממשקים

| בטיוטה המקורית | FFCrate |
| --- | --- |
| `log.transports.file, log.level` | תעודת עיתונאים ואסיפה |
| `main/renderer logs, scope` | אבחון מארח ויצוא |

## הסבת התכונה

כתוב את ההקשרים של ספין/main, רמות הקבצים והסיבוב.הזיזו את אירועי מחזור החיים ל-Journal ולהשאיר פיקוד אבחון יקר למשתמש.

### רשומות, רמות וגרסה

צמצום קטגוריות ושדות לאירועים מובנים, תוך התעלמות מהשדה המפורש כדי לקשר את כתב העת להדמויות.

`release_input.rs`

```rust
use std::path::Path;

struct Release<'a> {
    platform: &'a str,
    version: &'a str,
    signed_bundle: &'a Path,
}

fn accept(manifest: &Release<'_>, expected_platform: &str) -> Result<(), &'static str> {
    if manifest.platform != expected_platform || manifest.version.is_empty() {
        return Err("release does not match the selected platform");
    }
    if !manifest.signed_bundle.is_file() {
        return Err("missing signed bundle");
    }
    Ok(())
}
```

**בדיקת השינויים**

השווה את ההקלטה החדשה, ה-Reboot וגרסת פריטים.

### איסוף ויצוא של הדו"ח

לאחסן את תגי החלון והתהליך ב יומן, לשלוח את הסימון לפקודה מפורשת לאחר שהשדות מסוננים.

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

בדוק את הדו"ח המקומי משתי חלונות ומחביא שדות רגישים.

## בדקו את התוצאה

בדוק את השימור של האירועים האחרונים לאחר התאונה ואת היעדר סודות בשדות המייצאים.

## במה FFCrate תומך

שרת ה-Aggregation and Application logging נשאר חלק מהיישום.

[תיעוד FFCrate](/he/api/#ffcrate-diagnostics) · [מקור ראשוני](https://github.com/megahertz/electron-log)
