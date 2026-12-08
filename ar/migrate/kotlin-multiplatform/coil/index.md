# Coil ⁇ FFCrate

المكتبة؛ التغطية الجزئية

969 11 نجوم جيت هوب في 2026-12-04. [مصدر المؤشر](https://github.com/coil-kt/coil)

## مطابقة واجهات API

| في المشروع الأصلي | In the FFCrate |
| --- | --- |
| `AsyncImage, ImageRequest, ContentScale` | الصورة، الصندوق، الموارد |
| `ImageLoader, MemoryCache, DiskCache` | ffcrate-cache and option key |

## انقل الوظيفة

توفير مفاتيح نموذجية، وتحديد القيود، وملاك الأماكن/النقل، والتحويل، والإحالة إلى ffcrate-assets/الصراصير للتزيين والتخزين، واستخدام الصورة مع المطابقة المختارة.

### حجم الحمولة والمحتوى

حدد حجم الحاوية وتناسبها، وقد لا تكون الصورة متاحة حتى الصورة الاحتياطية، وتحديد هوية صاحب المكان، وحالة الخطأ.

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

check for different aspect ratios and unavailable resources.

[مرجع المثال](/ar/components/image/)

### المفاتيح والذاكرة/المخابرات

(ب) يشمل اليورانيوم، والحجم، والتحول في المفتاح، والنظر في التكلفة التقريبية في البوتات.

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

تحقق من حجمين من طراز URL وضغط على الحد الأقصى.

## تحقّق من النتيجة

تحقق من إعادة ظهور المخبأ، التصفيق السريع، إلغاء التخلص، والإسعاف والذاكرة.

## ما يدعمه FFCrate

ويتوقف التناقص على الجهة المضيفة، وتعتمد سياسات الاختناق، وأشكاله، والنقل الانتقائي للمصابين بمرض الغدة الدرقية المكبسة.

[توثيق FFCrate](/ar/api/#ffcrate-cache) · [المصدر الرئيسي](https://coil-kt.github.io/coil/)
