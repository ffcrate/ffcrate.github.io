# مشغل فيديو ⁇ FFCrate

المكتبة؛ التغطية الجزئية

## مطابقة واجهات API

| في المشروع الأصلي | In the FFCrate |
| --- | --- |
| `VideoPlayerController, VideoPlayer` | Player::open_inline and Source |
| `seekTo, setLooping, dispose` | `Control, PlaybackOptions, fullscreen, close` |

## انقل الوظيفة

حرّكوا المتحكمين في البداية و حالة المصدر، التقدم والخطأ ffcrate-video السطح و بشكل صريح توقفه عندما تغلق الشاشة

### المراقب المالي والسطحي

أعطِ متحكم واحد هوية، يَعطي نفس السطحِ، يُجيبُ على الحالةِ قبل أَنْ يَظْهرُ زرَّ اللعبَ.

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

تحقق من المصدر المفقود والإعداد والتوقف في البطاقة.

### البحث، والنقاش، والتخلّص الكامل

ضعي الموقع و الدورة بشكل مستقل، أغلقي المورد عندما تحذفين المالك، تحققي من الـ(بي بي بي) فقط على الجهة اليمنى.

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

اقلب الشاشة أثناء العزف وقارن الموقع

## تحقّق من النتيجة

تحقق من البحث عن العازل، التجديد، بي بي بي، وتغيير المصدر في العزف النشط.

## ما يدعمه FFCrate

وتعتمد رموز النظام، ونظام HLS، ودعم الشكل على الجهة المضيفة.

[توثيق FFCrate](/ar/api/#ffcrate-video) · [المصدر الرئيسي](https://pub.dev/packages/video_player)
