# FFCrate

הספרייה צריכה מתאם

3,381 GitHub) GStreamer מראות כוכבים ב-2026-12-04. [מקור אינדיקטור](https://github.com/GStreamer/gstreamer)

## מיפוי ממשקים

| בטיוטה המקורית | FFCrate |
| --- | --- |
| `uridecodebin, appsink, video sink` | ffcrate-video עבור Playback או GStreamer הנמל |
| `GstBus, EOS, pipeline state` | פעולה, תוצאה, אירוע קרוב ומארח |

## הסבת התכונה

תאורה גבוהה את הדרישות למקור, קידוד, טרנספורמציה ועיבוד זרימה. השתמש ffcrate-video כדי לשחק, ולהשאיר צינורות מורכבים בשירות המארח.

### צינור, כיור ווידאו מוטבע

עבור השמעה רגילה, ציין את המקור ואת מזהה. Leave yourצנרת עם עיבוד מסגרת ב מתאם Native מיוחד.

`video.rs`

```rust
#[cfg(feature = "video")]
use ffcrate::{
    system::{Request, Source},
    video::{Control, PlaybackOptions, Player},
};

#[cfg(feature = "video")]
fn play_inline(source: &Source) -> Request {
    Player::new(40).open_inline(41, source, PlaybackOptions::default())
}

#[cfg(feature = "video")]
fn pause() -> Request {
    Player::new(40).control(42, Control::Pause)
}

#[cfg(feature = "video")]
fn close() -> Request {
    Player::new(40).close(43)
}
```

**בדיקת השינויים**

השוואת קובץ פתיחה ושגיאה קודר.

### אוטובוס, EOS וניקוי

לתרגם את הצהרות ההטענה/המשחק/טרור ואת אות הסיום של ההודעה באמצעות מזהה של משאב שעדיין פעיל.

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

סגרו את הסרטון לפני עיבוד ה- EOS ופותח עוד.

## בדקו את התוצאה

בדוק עבור שינוי עמדה, שגיאות מקור, שחרור משאבים, שחזור רשת.

## במה FFCrate תומך

FFCrate מספק את פני השטח ואת הפעולות של השחקן.חבר את קודמני המשתמש באמצעות מתאם נפרד.

[תיעוד FFCrate](/he/api/#ffcrate-video) · [מקור ראשוני](https://gstreamer.freedesktop.org/documentation/)
