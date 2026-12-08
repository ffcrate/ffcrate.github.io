# AndroidX Media3 - FFCrate

ארכיון תגיות: Partial Cover

3,104 כוכבי GitHub ב 2026-12-04. [מקור אינדיקטור](https://github.com/androidx/media)

## מיפוי ממשקים

| בטיוטה המקורית | FFCrate |
| --- | --- |
| `ExoPlayer, PlayerView, MediaItem` | `ffcrate-video, inline Player, Source` |
| `MediaSessionService, TrackSelection, PiP` | MediaMetadata, subtitle_שפה ו- PiP |

## הסבת התכונה

דילוט שחקן, ExoPlayer Datasource ו MediaSession.הזיז את פני השטח, לשחק מצב, והוראות ffcrate-video חיצוני, ולהשאיר את המארח Media3 עבור DRM ומקורות מיוחדים.

### ExoPlayer and Surface

מקרה אחד של שחקן הוא שרשראות על פני השטח אחד על ידי מפתח. דילוט משחק כאשרReady, מוכנות רשת וטעייה.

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

משחק ראשון , ולאחר מכן קרוב וחוזר על הפתיחה.

### MediaSession, Subtitles & PiP

בדוק את הזמינות של מערכת ההפעלה של המארחת.הזיז צ'נג ובחירת המסלול בנפרד אם התסריט משתמש בהם.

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

בדוק את מסך נעילה, לעקוב אחר שינוי ולחזור מהפיפ.

## בדקו את התוצאה

בדוק את הוראות BT/lock-screen, לשנות את המסלול, המיקום והמשחק בעת סגירת החלון.

## במה FFCrate תומך

FFCrate משתמש בשחקן מערכת מארחת. Media3 Datasource/DRM/offline צינורות יש לשלב בנפרד.

[תיעוד FFCrate](/he/api/#ffcrate-video) · [מקור ראשוני](https://developer.android.com/media/media3)
