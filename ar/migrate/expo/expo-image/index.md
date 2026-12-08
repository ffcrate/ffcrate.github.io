# FFCrate

المكتبة؛ التغطية الجزئية

:: 290 683 7 نانوغراماً مربعاً؛ تنزيلات مستهلكة من أجل 2026-11-26 - 2026-12-02. [مصدر المؤشر](https://api.npmjs.org/downloads/point/2026-11-26:2026-12-02/expo-image)

## مطابقة واجهات API

| في المشروع الأصلي | In the FFCrate |
| --- | --- |
| `Image, contentFit, placeholder` | `Image, ImageFit, fallback` |
| `cachePolicy, prefetch, recyclingKey` | ffcrate-assets and ffcrate-cache |

## انقل الوظيفة

المصدر المميت، مالك المكان، فويت، إعادة التدوير، وشرطة الكاشيب، وإنقاذ الموارد بمفتاح النسخ، والحدّ من حجم التزيين، وإظهار مالك المكان حتى جاهز.

### الحاويات والأبعاد والملاءمة

وفّر الحاوية ونقطة الصلاحية والمراجع، يُبنى صاحب المسكن على توافر الموارد المهددة.

`image.rs`

```rust
use ffcrate::{ImageFit, Node, component, hooks::Scope, view};

#[component]
fn image(cx: &mut Scope<'_>) -> Node {
    let cover = use_state(|| false);
    let fit = on_press(|e| cover.update(e, |value| !value));
    let (mode, label) = if *cover.get() {
        (ImageFit::Cover, "to register")
    } else {
        (ImageFit::Contain, "fill in")
    };
    view! {
        <Column gap={8.0}>
            <Image src="/assets/preview/press.png" accessible_name="Illustration of the print" height={122.0} fit={mode}/>
            <Button key={fit} action={fit} label={label}/>
        </Column>
    }
}
```

**التحقّق من التغييرات**

Experience cover, contain, and unavailable URIs.

[مرجع المثال](/ar/components/image/)

### النقدية والتجهيزات الأولية وتغيير المصادر

ومفتاح الصورة المتدهورة يعتمد على المورد والتحويل، ولخط إعادة الاستخدام، يزيل حالة الحمولة السابقة.

`memory_cache.rs`

```rust
#[cfg(feature = "cache")]
use ffcrate::cache::{Limits, MemoryCache};

#[cfg(feature = "cache")]
fn thumbnail(
    cache: &mut MemoryCache<Vec<u8>>,
    key: &str,
    load: impl FnOnce() -> Vec<u8>,
) -> Vec<u8> {
    if let Some(bytes) = cache.get(key) {
        return bytes.clone();
    }
    let bytes = load();
    let _ = cache.insert(key.to_owned(), bytes.clone(), bytes.len() as u64);
    bytes
}

#[cfg(feature = "cache")]
fn thumbnails() -> MemoryCache<Vec<u8>> {
    MemoryCache::new(Limits {
        max_total_bytes: Some(32 * 1024 * 1024),
        ..Limits::default()
    })
}
```

**التحقّق من التغييرات**

وسرعان ما تخترق البطاقات وتتأكد من أن صورة شخص آخر لا تلمح.

## تحقّق من النتيجة

التحقق من استبدال المصدر عند التنظيف، والتحميل المكعب/الخط، والشفافية، والتوسع.

## ما يدعمه FFCrate

وتتاح أشكال الحرق والتزيين بطرق مختلفة.

[توثيق FFCrate](/ar/api/#ffcrate-assets) · [المصدر الرئيسي](https://docs.expo.dev/versions/latest/sdk/image/)
