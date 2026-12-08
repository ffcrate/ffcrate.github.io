# FFCrate

ארכיון תגיות: Partial Cover

1,828 GitHub - Sentry for React Native Stars at 2026-12-04. [מקור אינדיקטור](https://github.com/getsentry/sentry-react-native)

## מיפוי ממשקים

| בטיוטה המקורית | FFCrate |
| --- | --- |
| `breadcrumbs, release, environment` | Journal, Assemblies metadata and לייצא גבולות |
| `captureException, beforeSend, symbolication` | דו"ח מקומי, מסנן ויצוא גבולות |

## הסבת התכונה

להעביר את הלחם ולבנות מזהה ל-Journal המקומי שלך, לאפשר את התשלום עבור אירועי הפלטפורמה הרצויים.יצוא וסמליות השרת להתחבר לגבול המוצר.

### אירועים, מגזין וגרסה

Define את דיאגרמת האירוע המקומי ואת שיטת הסימוניזציה על פי הגרסה, להשאיר את הggregation ואת הודעות בשילוב עם השירות שנבחר.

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

לוודא שהשיא מהגרסה החדשה תואמת למבנה הרצוי.

### טעויות, פרטיות ועומס

שמור את סוג האירוע, סטטוס וזמין לבנות קישור ערכי מסנן לפני הקלטת ולשלוח תחת חוזה מפורש.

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

ליצור glitch מבחן, להרים את הדו"ח לאחר השיקום, ולהשוות את שדות ההסוואה.

## בדקו את התוצאה

להקליט את הירידה בתהליך הבדיקה, לבדוק את ההתאוששות של הגל ולתאם את הסמלים של גרסת הבנייה.

## במה FFCrate תומך

FFCrate יש אבחון מקומי, ו aggregation, סמליזציה, וטריגה בין שירותים נשאר קוטור חיצוני.

[תיעוד FFCrate](/he/api/#ffcrate-diagnostics) · [מקור ראשוני](https://docs.sentry.io/platforms/react-native/)
