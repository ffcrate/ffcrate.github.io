# מקור: FFCrate

SDK - כיסוי חלקי

## מיפוי ממשקים

| בטיוטה המקורית | FFCrate |
| --- | --- |
| `AVPlayer, AVPlayerLayer, AVPlayerItem` | `ffcrate-video, inline Player, Source` |
| `AVCaptureSession, AVCaptureDeviceInput` | מצלמה, Facing and Fiter for Special Formats |

## הסבת התכונה

בנפרד AVCaptureSession, AVPlayer ו- Media Edit.עבור מצלמה ו- Playback, השתמש ffcrate-media/video/audio. עבור מסננים מורכבים וייצוא, להשאיר את גשר AVFoundation.

### AVPlayer ושכבה

הזיזו את השליטה על המקור והמצב של השחקן, בחרו את ה- Subtitle/media Meeting בהתאם ליכולות של המארח.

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

Go to fullscreen and back to Inline, בדוק את המיקום.

### מצלמה, לכידת ופורמטים

התחל/stop חלק מהמסך הנראה לעין, בדוק בנפרד את תבנית המסגרת ואת הגישה ללכידת פלט.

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

סוגר את המסך לפני אירוע המצלמה ומאשר את שחרור הפגישה.

## בדקו את התוצאה

בדוק את הפגישה וידאו / אודיו, סגירת מצלמה, הפרעה וזמינות של מסלולים נדרשים וקודקים.

## במה FFCrate תומך

עורך ציר הזמן, יצוא ארוך וגישה מלאה לצוות תלויה בסגל.

[תיעוד FFCrate](/he/api/#ffcrate-media) · [מקור ראשוני](https://developer.apple.com/av-foundation/)
