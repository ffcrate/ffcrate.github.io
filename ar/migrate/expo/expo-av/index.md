# Expo Audio / Expo Video ⁇ FFCrate

المكتبة؛ التغطية الجزئية

## مطابقة واجهات API

| في المشروع الأصلي | In the FFCrate |
| --- | --- |
| `useVideoPlayer, VideoView, replace` | `ffcrate-video, Player::open_inline, close` |
| `useAudioPlayer, media controls, subtitles` | `ffcrate-audio, ffcrate-video, MediaMetadata` |

## انقل الوظيفة

Dilute audio, video and media session politics. Use ffcrate-audio للصوت ffcrate-video للسطح والموقع والملكية الفرعية والقيادة، اختبارات منفصلة للخلفية.

### اللاعبين في مجال البناء والإغلاق

اللاعب يحتاج هويّة دائمة و مالك السطح الصحيح لذا حافظ على موقعك للمسح الكامل والخلف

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

ابدأي اللعب، اذهبي لفحص كامل وارجعي للبطاقة

### الصوت، جلسة الإعلام والترجمة

نشر السمع والفيديو في الطرود، إضافة فقط الملامح المرغوبة. API.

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

تحقق من توقف الشاشة القفلية و لا وظيفة على البرمجيات غير المدعومة.

## تحقّق من النتيجة

أعيدي تشغيل الشاشة بمفاتيح سمعية نشطة، وتحققي من وسائل الإعلام، و بي بي، و العنوان الفرعي، وقطع الإتصال، والاستجابات غير المدعومة.

## ما يدعمه FFCrate

ويتوقف الدعم المقدم للشراكات الإلكترونية، وإدارة المخاطر المؤسسية، والعزل، والشكل على الجهة المضيفة والمصدر.

[توثيق FFCrate](/ar/api/#ffcrate-video) · [المصدر الرئيسي](https://docs.expo.dev/versions/latest/sdk/video/)
