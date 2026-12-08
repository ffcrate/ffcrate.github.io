# Gtreamer ⁇ FFCrate

المكتبة: تحتاج إلى مكيّف

381 3 غيت هوب - نجوم مرآة من طراز Gtreamer في 2026-12-04. [مصدر المؤشر](https://github.com/GStreamer/gstreamer)

## مطابقة واجهات API

| في المشروع الأصلي | In the FFCrate |
| --- | --- |
| `uridecodebin, appsink, video sink` | ffcrate-video for playback or GStreamer port |
| `GstBus, EOS, pipeline state` | الإجراء، النتيجة، الحدث الوشيك والمضيف |

## انقل الوظيفة

إبراز الاحتياجات المتعلقة بالمصدر، والتزيين، والتحول، وتجهيز التدفق. ffcrate-video للعب وترك خطوط الأنابيب المعقدة في الخدمة المضيفة

### Pipeline, sinks and embedded video

للظهور الطبيعي، تحديد المصدر والهوية. ترك خطوط الأنابيب الخاصة بك مع تجهيز الإطارات في مكيّف محلي متخصص.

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

Compare file opening and decoder error.

### الحافلات، ونظافة الطاقة، والتنظيف

ترجمة دول التحميل/اللعب/الطوارئ وإشارة الإنهاء جهز الرسالة باستخدام هوية مورد لا يزال نشطاً

`query_result.rs`

```rust
#[derive(Default)]
struct Query<T> {
    active: u64,
    result: Option<Result<T, String>>,
}

impl<T> Query<T> {
    fn start(&mut self) -> u64 {
        self.active += 1;
        self.active
    }

    fn finish(&mut self, ticket: u64, result: Result<T, String>) -> bool {
        if self.active != ticket {
            return false;
        }
        self.result = Some(result);
        true
    }
}
```

**التحقّق من التغييرات**

أغلق الفيديو قبل تجهيز مكتب خدمات الرقابة الداخلية وفتح شريط آخر.

## تحقّق من النتيجة

التحقق من تغيير الموقع، وأخطاء المصدر، والإفراج عن الموارد، واسترداد الشبكة.

## ما يدعمه FFCrate

FFCrate يوفر سطح اللاعب وعملياته، ويربط شتات المستخدم من خلال مكيف منفصل.

[توثيق FFCrate](/ar/api/#ffcrate-video) · [المصدر الرئيسي](https://gstreamer.freedesktop.org/documentation/)
