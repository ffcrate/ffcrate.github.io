# FFCrate

SDK − Partial coverage

## مطابقة واجهات API

| في المشروع الأصلي | In the FFCrate |
| --- | --- |
| `AVPlayer, AVPlayerLayer, AVPlayerItem` | `ffcrate-video, inline Player, Source` |
| `AVCaptureSession, AVCaptureDeviceInput` | آلة تصوير وتفتيش واختيار لرسم الخرائط الخاصة |

## انقل الوظيفة

(ب) الاختبارات المستقلة والتحرير الصوتي لأجهزة التصوير والعبوات، استخدام ffcrate-media/video/audio، في أجهزة التصفيف والصادرات المعقدة، مغادرة جسر التلفزة.

### AVPlayer and layer

نقل السيطرة على مصدر اللاعب وحالته، واختيار جلسة العنوان الفرعي/الوساطة وفقاً لقدرات المضيف.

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

الذهاب إلى الشاشة الكاملة والعودة إلى الخط، تحقق من الموقع.

### آلة تصوير وجلسة تصوير وشكل

ابدأ/توقف جزء من الشاشة المرئية تحقق بشكل منفصل من الشكل الإطاري والحصول على النواتج.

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

**التحقّق من التغييرات**

أغلقي الشاشة قبل جلسة التصوير وتأكدي من إطلاق الدورة

## تحقّق من النتيجة

تحقق من جلسة الفيديو/الديو، وإغلاق الكاميرا، وقطع وتوافر المسارات والرموز المطلوبة.

## ما يدعمه FFCrate

ويعتمد محرر الجدول الزمني، والصادرات الطويلة، والوصول الكامل إلى الموظفين على المكيف.

[توثيق FFCrate](/ar/api/#ffcrate-media) · [المصدر الرئيسي](https://developer.apple.com/av-foundation/)
