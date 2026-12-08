# FFCrate

ארכיון תגיות: Partial Cover

1,333,689 npm) הורדת הדפסה ל-2026-11 - 2026-1202. [מקור אינדיקטור](https://api.npmjs.org/downloads/point/2026-11-26:2026-12-02/expo-print)

## מיפוי ממשקים

| בטיוטה המקורית | FFCrate |
| --- | --- |
| `printAsync({ uri }), PDF` | `ffcrate-print::pdf, Source` |
| `printToFileAsync, html, margins` | הכנת PDF ופרסום |

## הסבת התכונה

הדור בנפרד של מסמך, תצוגה מקדימה של PDF והדפסה. עבור PDF גמור, פתח דיאלוג מערכתי, ייצוא HTML ל- PDF על ידי שרת או פלטפורמה נפרדת.

### הדפסה PDF ומסמכים

להעביר את המקור כמקור הניתן לאימות, ולשקול את התוצאה כתגובה מערכתית.

`print.rs`

```rust
#[cfg(feature = "document-services")]
use ffcrate::{
    print,
    system::{Reply, Request, Source, Status},
};

#[cfg(feature = "document-services")]
fn print_order(path: &str) -> Option<Request> {
    let document = Source::new(path)?;
    Some(print::pdf(52, &document, "Orders"))
}

#[cfg(feature = "document-services")]
fn print_result(reply: &Reply) -> &'static str {
    match reply.status {
        Status::Ready => "Print request accepted",
        Status::Cancelled => "Cancelled",
        _ => "Printing unavailable",
    }
}

#[cfg(feature = "document-services")]
fn print_command(path: &str) -> Option<ffcrate::WindowCommand> {
    Some(print_order(path)?.into())
}
```

**בדיקת השינויים**

בדוק כדי לבטל את הדו-שיח של המערכת ו- PDF עם דפים מרובים.

### תפוקה HTML וקובץ זמני

שמור את תבנית ההדפסה של HTML בגנרטור PDF מתאים לפני הדפסה, לשמור את הקובץ הזמני ולבדוק את היושרה שלו.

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

השוואת שדות, דף פורץ, וטעינה תמונה לא מקוונת.

## בדקו את התוצאה

בדוק את A4 ומכתב, גודל שדה, ביטול וכישלון של המדפסת שנבחרה.

## במה FFCrate תומך

פריסת הדפדפן של Universal HTML ב- PDF אינה נכללת ב- ffcrate-print.

[תיעוד FFCrate](/he/api/#ffcrate-print) · [מקור ראשוני](https://docs.expo.dev/versions/latest/sdk/print/)
