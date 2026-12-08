# Qt Multimedia ⁇ FFCrate

SDK − Partial coverage

123 نجوم جيت هوب في 2026-12-04 [مصدر المؤشر](https://github.com/qt/qtmultimedia)

## مطابقة واجهات API

| في المشروع الأصلي | In the FFCrate |
| --- | --- |
| `QMediaPlayer, QVideoSink, QMediaFormat` | ffcrate-video and Player |
| `QCamera, QMediaCaptureSession` | `Camera::open/close, media capture` |

## انقل الوظيفة

محرر وسيط مختار، مختص بالعرض ومدخلات صوتية، منتشرة إلى ffcrate-video, ffcrate-media و ffcrate-audio- الشفرة العرفية والإدماج من D-Bus يتركان المضيف.

### Video and state of transport

تم التأكد من الشفرة قبل التبديل، مركز لاعب الوصل والسطح بواسطة الهوية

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

تحقق من تجهيز الشكل غير المدعوم والتماسه.

### آلة تصوير واستيلاء وأجهزة

ربط مدى الحياة في جلسة التقاط الشاشة، وحدد الأشكال والأذون اللازمة لكل مضيف.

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

Revoke permission, reopen and stop the session.

## تحقّق من النتيجة

تحقق من التصاريح، وقدرات الشفرة، والحجم، والاستعادة السطحية.

## ما يدعمه FFCrate

Access to Linux and third-party backend codecs are not supported in FFCrateالوقت الحاضر المشترك

[توثيق FFCrate](/ar/api/#ffcrate-video) · [المصدر الرئيسي](https://doc.qt.io/qt-6/qtmultimedia-index.html)
