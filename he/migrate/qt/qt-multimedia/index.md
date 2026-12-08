# Qt Multimedia - FFCrate

SDK - כיסוי חלקי

123 כוכבי GitHub 2026-12-04. [מקור אינדיקטור](https://github.com/qt/qtmultimedia)

## מיפוי ממשקים

| בטיוטה המקורית | FFCrate |
| --- | --- |
| `QMediaPlayer, QVideoSink, QMediaFormat` | ffcrate-video ושחקן |
| `QCamera, QMediaCaptureSession` | `Camera::open/close, media capture` |

## הסבת התכונה

בחר MediaPlayer, CaptureSession and Audio קלטs, התפשט ל- ffcrate-video , ffcrate-media ו- ffcrate-audio . Custom Codecs ו- D-Bus תעזבו את המארח.

### וידאו ומדינת תחבורה

בדוק קידודים נתמך לפני החלפת הסטטוס של שחקן הקישור ועל פני השטח על ידי מזהה.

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

בדוק את עיבוד הפורמט הבלתי נתמך וחיפוש.

### מצלמה, לכידת ומכשירים

קישור לתוחלת החיים של הפגישה הלוכדת למסך.קבע את הפורמטים והרשאות הדרושים לכל מארח.

`camera.rs`

```rust
use ffcrate::{
    media::{Barcode, BarcodeFormat, Camera, Facing},
    system::{Reply, Request},
};

fn open_preview() -> Request {
    Camera(101).open(201, Facing::Back)
}

fn scan_once() -> Request {
    Camera(101).scan(202, &[BarcodeFormat::Qr])
}

fn read_scan(reply: &Reply) -> Option<String> {
    Barcode::from_reply(reply)?
        .into_iter()
        .next()
        .map(|code| code.value)
}

fn leave_screen() -> Request {
    Camera(101).close(203)
}
```

**בדיקת השינויים**

אישור ההתחדשות, פתח ועצור את הפגישה.

## בדקו את התוצאה

בדוק את הרשאות, יכולות של קודים, נפח ושיקום פני השטח.

## במה FFCrate תומך

גישה ללינוקס וקודמי גב של צד שלישי אינם נתמכות ב- FFCrate 's משותף ריצה.

[תיעוד FFCrate](/he/api/#ffcrate-video) · [מקור ראשוני](https://doc.qt.io/qt-6/qtmultimedia-index.html)
