# Lottie ⁇ FFCrate

المكتبة؛ التغطية الجزئية

32,786 GitHub · lottie-web stars at 2026-12-04. [مصدر المؤشر](https://github.com/airbnb/lottie-web)

## مطابقة واجهات API

| في المشروع الأصلي | In the FFCrate |
| --- | --- |
| `Lottie JSON, TGS, dotLottie` | `Lottie::parse, DotLottie::animation, Node::lottie_frame` |
| `markers, playSegments, dotLottie themes` | `Playback, Lottie::markers, DotLottie::animation_with_theme` |

## انقل الوظيفة

افتح ملف Lottie JSON أو TGS باستخدام `Lottie::parse`. من أرشيف dotLottie اختر تركيبة عبر `DotLottie::animation`. فعّل ميزة `lottie` لرسم إطار معيّن في المشهد.

### حمّل تركيبة وارسم إطارًا منها

حلّل الملف مرة واحدة واحتفظ بالتركيبة في التطبيق. استخدم `Lottie::parse_with_assets` لملف JSON يشير إلى ملفات يوفّرها محمّل الموارد. مرّر الإطار الحالي إلى الواجهة.

`lottie_frame.rs`

```rust
use ffcrate::{
    Node,
    media::animation::{DotLottie, Error, Lottie, Palette},
    view,
};

fn open_animation(bundle: &[u8], animation: &str) -> Result<Lottie, Error> {
    DotLottie::parse(bundle)?.animation(animation)
}

fn animation_view(clip: &Lottie, frame: f64) -> Result<Node, Error> {
    let art = Node::lottie_frame(clip, frame, [144, 144], Palette::default())?
        .accessible_name("Orbit animation");
    Ok(view! { <View>{art}</View> })
}
```

**التحقّق من التغييرات**

افتح تركيبة مرفقة وقارن إطارات البداية والوسط والنهاية بالمشغّل الأصلي.

### احتفظ بموضع العرض وتعامل مع المؤثرات غير المدعومة

استخدم `Playback` للمقطع والوقت المنقضي. في dotLottie 2 اختر مظهرًا بالاسم باستخدام `animation_with_theme`. أبقِ الإطار عند تبديل المظهر. إذا أبلغ `unsupported()` عن مؤثر تحتاجه، فوفّر موردًا مرسومًا مسبقًا لهذه التركيبة.

**التحقّق من التغييرات**

توقّف مؤقتًا عند علامة، وغيّر المظهر ثم استأنف التشغيل. تأكّد من بقاء الإطار في المقطع نفسه.

## تحقّق من النتيجة

في مثال Animation، شغّل Orbit وأوقفه مؤقتًا ثم اضغط Step. غيّر لوحة الألوان وتحقّق من ثبات رقم الإطار. قارن تركيبتك عند الإطارات نفسها في المشغّلَين.

## ما يدعمه FFCrate

يدعم العارض أشكال 2D والتدرّجات والأقنعة وطبقات العزل وصور PNG ومحارف النص المصدّرة. تحتاج مؤثرات After Effects المتقدمة والتعبيرات وآلات حالات dotLottie إلى طريقة أخرى. افحص Lottie::unsupported وقارن الإطارات قبل النشر.

[توثيق FFCrate](/ar/libraries/animation/) · [المصدر الرئيسي](https://lottie.github.io/lottie-spec/1.0.1/)
