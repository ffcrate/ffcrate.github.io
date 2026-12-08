# AndroidX Media3 ⁇ FFCrate

المكتبة؛ التغطية الجزئية

3104 نجوم جيت هوب في 2026-12-04. [مصدر المؤشر](https://github.com/androidx/media)

## مطابقة واجهات API

| في المشروع الأصلي | In the FFCrate |
| --- | --- |
| `ExoPlayer, PlayerView, MediaItem` | `ffcrate-video, inline Player, Source` |
| `MediaSessionService, TrackSelection, PiP` | MediaMetadata, subtitle_language and PiP |

## انقل الوظيفة

"اللاعب المحترم" "مصدر بيانات "إكس بلايير" و "الوساطة" حرّك السطح، ولعب دور الدولة، وخارجي ffcrate-video أوامر، وترك مضيف وسائط الإعلام 3 لإدارة المخاطر المؤسسية والمصادر الخاصة.

### ExoPlayer and Surface

إحدى حالات (بلاير) مُقيدة على سطح واحد بالمفتاح، مُحَدّد مسرحية (وينريدي)، وجاهز الشبكة وخطأها.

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

**التحقّق من التغييرات**

أول مسرحية، ثم إغلاق وتكرار الافتتاح.

### الوساطة، الترجمة التحريرية، بي بي بي

تحقق من مدى توافر دورة نظام المضيف حرّكوا المخبأ وتتبعوا الإختيار بشكل منفصل إذا استخدمهم السيناريو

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

**التحقّق من التغييرات**

تحقق من الشاشة القفلية، تغيير المسار والعودة من بي بي.

## تحقّق من النتيجة

تحقق من أوامر بي تي/لوك-شاشة، تغيير المسار، الموقع والعزف عند إغلاق النافذة.

## ما يدعمه FFCrate

FFCrate (ب) استخدام لاعب في النظام المضيف - يلزم إدماج مصدر البيانات/خط أنابيب إدارة البيانات/الخط المباشر على نحو منفصل.

[توثيق FFCrate](/ar/api/#ffcrate-video) · [المصدر الرئيسي](https://developer.android.com/media/media3)
