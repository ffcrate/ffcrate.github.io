# וידאו: FFCrate

ארכיון תגיות: Partial Cover

## מיפוי ממשקים

| בטיוטה המקורית | FFCrate |
| --- | --- |
| `useVideoPlayer, VideoView, replace` | `ffcrate-video, Player::open_inline, close` |
| `useAudioPlayer, media controls, subtitles` | `ffcrate-audio, ffcrate-video, MediaMetadata` |

## הסבת התכונה

אודיו דילוט, וידאו ופוליטיקה של הפגישה התקשורתית. השתמש ffcrate-audio עבור קול ו ffcrate-video עבור פני השטח, מיקום, כתוביות ופקודות.

### שחקן וסגירה

השחקן צריך מזהה קבוע ובעל פני השטח הנכונים, כך לשמור על המיקום שלך למסך מלא ולעבורות אחוריות.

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

מתחיל לשחק, ללכת למסך מלא ולחזור אל הכרטיס.

### סאונד, תקשורת וכתוביות

להפיץ אודיו ווידאו לתוך חבילות, להוסיף רק את התכונות הרצויות. Media Meeting ו- PiP להתחבר לאחר בדיקת API המארח.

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

בדוק את הפסקת מסך נעילה וללא תפקוד על מערכת ההפעלה שאינה תומכת.

## בדקו את התוצאה

שמור את המסך עם אודיו פעיל, לבדוק מפתחות מדיה, PiP, כתוביות, הפרעות קריאה ותשובות לא נתמך.

## במה FFCrate תומך

תמיכה ב- PiP, DRM, buffering, ופורמטים תלויים המארח והמקור.

[תיעוד FFCrate](/he/api/#ffcrate-video) · [מקור ראשוני](https://docs.expo.dev/versions/latest/sdk/video/)
