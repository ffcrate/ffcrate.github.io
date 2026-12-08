# FFCrate

ארכיון תגיות: Partial Cover

1,595,452 npm) @tauri-apps/plugin-dialog הורדות עבור 2026-11 - 2026-12-02. [מקור אינדיקטור](https://api.npmjs.org/downloads/point/2026-11-26:2026-12-02/@tauri-apps/plugin-dialog)

## מיפוי ממשקים

| בטיוטה המקורית | FFCrate |
| --- | --- |
| `open, filters, directory` | ffcrate-pickers ובקשת הקלדה |
| `save, ask, confirm` | בחירת המערכת, דילוג, קובץ ממולא |

## הסבת התכונה

התאמת פתוח/save, סוגי מסמך, בחירה מרובה ומקור התיקיה הסטנדרטית.קישור הקובץ המתקבל לסצנה באמצעות התוצאה המדוייקת.

### בחירת קובץ כדי לפתוח

ציין את הסוג של משאבים שנבחרו ומסננים על ידי מערכת ההפעלה.מעבד את התוצאה של ביטול בנפרד מהתפקוד לא זמין.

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

לבדוק את הבחירה, ביטול וחוסר זמינות של בוחרים על המארח.

### שימור ואישור

שמור שם ברור, בדיקת הרחבה ובקשת החלפת.תוכן Publish שכבר אומת עם כללי מערכת ההפעלה.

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

בדוק את הסירוב לנסח ולהציל לתיקיה בלתי נגישה.

## בדקו את התוצאה

בדוק ביטול, בחירת קבצים מרובים, והקלטה לאחר בחירת נתיב במפורש.

## במה FFCrate תומך

הרשאות גישה ומערכת תלויות בפלטפורמה.

[תיעוד FFCrate](/he/api/#ffcrate-pickers) · [מקור ראשוני](https://v2.tauri.app/plugin/dialog/)
