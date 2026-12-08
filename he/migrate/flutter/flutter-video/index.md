# וידאו: FFCrate

ארכיון תגיות: Partial Cover

## מיפוי ממשקים

| בטיוטה המקורית | FFCrate |
| --- | --- |
| `VideoPlayerController, VideoPlayer` | Player::open_inline והמקור |
| `seekTo, setLooping, dispose` | `Control, PlaybackOptions, fullscreen, close` |

## הסבת התכונה

הזיזו את ההתחלזציה ואת מצב המקור, התקדמות וטעייה. בחר את פני השטח בנוי-in ffcrate-video ועצרו אותו במפורש בעת סגירת המסך.

### פיקוח ומשטח

תן לבקר אחד מזהה, לתת את אותו משטח, להגיב למצב לפני כפתור המשחק מופיע.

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

לבדוק את המקור החסר, הכנה והשהות בכרטיס.

### חיפוש, לולאה, נניח ומסך מלא

באופן עצמאי להגדיר את המיקום ואת המחזור.סגור את המשאב כאשר אתה מוחק את הבעלים, לבדוק את PiP רק על המארח הנכון.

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

להפוך את המסך במהלך השמעה ולהשוות את המיקום.

## בדקו את התוצאה

בדוק את החיפוש ב-buffering, התחדשות, PiP, ו-המקור משתנה ב- Active Playback.

## במה FFCrate תומך

מערכות decoders, HLS, ו-תבנית תמיכה תלויה המארח.

[תיעוד FFCrate](/he/api/#ffcrate-video) · [מקור ראשוני](https://pub.dev/packages/video_player)
