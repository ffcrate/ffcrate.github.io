# Rive ⁇ FFCrate

المكتبة: الحاجة إلى إضافة

275 1 نجوماً من طراز GitHub ; Rive native runtime at 2026-12-04. [مصدر المؤشر](https://github.com/rive-app/rive-runtime)

## مطابقة واجهات API

| في المشروع الأصلي | In the FFCrate |
| --- | --- |
| `Rive artboard, triggers, inputs` | Enum status, Motion, Teams |
| `.riv assets, mesh, runtime` | Vector Poses or Fallback Video |

## انقل الوظيفة

إزالة قائمة اللوحات الفنية، وآلات الدولة، والمدخلات، وللاطلاع على المشاهد البسيطة، نقل المخروط، والحركة، والرسم الانتقالي المطبعي، وبالنسبة للمكونات المعقدة، تواصل التصدير إلى شكل يمكن التحقق منه إلى جانب عقد حكومي.

### البارامترات الآلة الحكومية

مدخلات الانتقال العالية وقواعد الانتظار - بالنسبة لموجود تفاعلي، يؤكد المساندة أو نقل الولايات البسيطة إلى المشهد.

`typed_state.rs`

```rust
#[derive(Clone, Debug, Default, PartialEq, Eq)]
struct Orders {
    selected: Option<u64>,
}

enum Message {
    Select(u64),
    Leave,
}

fn reduce(state: &mut Orders, message: Message) {
    state.selected = match message {
        Message::Select(id) => Some(id),
        Message::Leave => None,
    };
}
```

**التحقّق من التغييرات**

أعطى الزناد أثناء التقدير النشط ومقارنة الانتقال.

### الصادرات والموارد الاحتياطية

والسيناريو البصري الأساسي هو التحرك السريع - إن التفاعل بين التكوين المعقد ينقذ المكيِّف أو التراجع الحاد أو الفيديوي يتفق على نحو منفصل.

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

تفقد الإطار البصري والسلوك المقبول خارج الخط.

## تحقّق من النتيجة

التحقق من تحويل المدخلات المتعددة والإطار السابق عند الإلغاء واستقرار حجم النمط.

## ما يدعمه FFCrate

ولا تتوفر الواردات.

[توثيق FFCrate](/ar/libraries/animation/) · [المصدر الرئيسي](https://github.com/rive-app/rive-runtime)
