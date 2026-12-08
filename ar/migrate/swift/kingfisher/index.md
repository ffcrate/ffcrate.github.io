# كينغ فيشر: FFCrate

المكتبة؛ التغطية الجزئية

24,422 GitHub stars at 2026-12-04. [مصدر المؤشر](https://github.com/onevcat/Kingfisher)

## مطابقة واجهات API

| في المشروع الأصلي | In the FFCrate |
| --- | --- |
| `KFImage, setImage, ImageProcessor` | الصور والصور والخيارات التحويلية |
| `ImageCache, cacheOriginalImage` | ffcrate-cache and option key |

## انقل الوظيفة

مجهزة بمفتاح خبز، ومجهزة، وذاكرة، وقرص، وأولوية تحميل، وتحميل المصيد مع ffcrate-assets، وعرض مع Image، وتحويل بيكس مع ffcrate-image.

### التحميل والتجهيز

:: أحجام الموارد التحويلية وطريقة التجهيز - التحقق من تحويل وحدة التخطيط العام أو وحدة تحليل أسعار الاستهلاك إلى الجهة المضيفة المختارة.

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

Compare the thumbnail trimming and the image substitution.

[مرجع المثال](/ar/components/image/)

### مفتاح الصياح والحدود

(ب) تحيي المصدر وجهاز القاذورات المجهزة، ويأخذ المخبأ في الحسبان الميزانية، ويضع الطلب مفتاحاً فريداً للتحول.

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

A single URL with two sizes should not give the same raster.

## تحقّق من النتيجة

تحقق من 2/3 xDPR, EXIF, reappearance from the cache and cancellation when exiting viewport.

## ما يدعمه FFCrate

تم إنشاء المجهزات و المشرفات بشكل منفصل

[توثيق FFCrate](/ar/api/#ffcrate-cache) · [المصدر الرئيسي](https://github.com/onevcat/Kingfisher)
