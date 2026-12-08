# FFCrate

ארכיון תגיות: Partial Cover

17230,652 npm) הורדה של מערכת ה-file-system עבור 2026-11 - 2026-12-02. [מקור אינדיקטור](https://api.npmjs.org/downloads/point/2026-11-26:2026-12-02/expo-file-system)

## מיפוי ממשקים

| בטיוטה המקורית | FFCrate |
| --- | --- |
| `File, Directory, Paths` | ffcrate-files, במאי ונכתב |
| `downloadFileAsync, DownloadResumable` | ffcrate-transfer , HTTP טווח, היכנס |

## הסבת התכונה

קח ffcrate-files עבור נתיבים, ffcrate-blob עבור פלחים, ו ffcrate-transfer עבור העגינה. על כל מערכת ההפעלה, לחלק פרטי, מטמון, משותף ו-Share-sheet יבוא.

### הגדרות ורשומות File/FileSystem

מסמכים נפרדים, מטמון וקבצים זמניים, חוסכים בהנהלת היעד, כך שפרסום האטום פועל בתוך מערכת הקבצים.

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

מדגימים את השגיאה אימות ולוודא שהקובץ הסופי לא השתנה.

### הורד, הפסקה וחידוש

שמור את מזהה האתחול ובדוק ETag /Range לפני העגינה.אל תתקשר לחסום תחבורה בעת בניית UI.

`query_result.rs`

```rust
#[derive(Default)]
struct Query<T> {
    active: u64,
    result: Option<Result<T, String>>,
}

impl<T> Query<T> {
    fn start(&mut self) -> u64 {
        self.active += 1;
        self.active
    }

    fn finish(&mut self, ticket: u64, result: Result<T, String>) -> bool {
        if self.active != ticket {
            return false;
        }
        self.result = Some(result);
        true
    }
}
```

**בדיקת השינויים**

Restart באמצע ההורדה ובדוק את ההילה הסופית.

## בדקו את התוצאה

בדוק ביטול, תוקףי שפם, SHA-256 וחידוש לאחר הפעלה מחדש, מערכת בדיקה בנפרד URIs.

## במה FFCrate תומך

האינטרנט משתמש במודל דפדפן ומחסוך הורדות. נתיבים מקומיים ו-SAF URIS מתנהגים אחרת.

[תיעוד FFCrate](/he/api/#ffcrate-files) · [מקור ראשוני](https://docs.expo.dev/versions/latest/sdk/filesystem/)
