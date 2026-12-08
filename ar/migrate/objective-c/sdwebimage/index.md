# SDWebImage ⁇ FFCrate

المكتبة؛ التغطية الجزئية

25,611 جيت هوب نجوم في 2026-12-04. [مصدر المؤشر](https://github.com/SDWebImage/SDWebImage)

## مطابقة واجهات API

| في المشروع الأصلي | In the FFCrate |
| --- | --- |
| `sd_setImage, placeholderImage` | الصورة، الصندوق، الموارد |
| `SDImageCache, SDImageTransformer` | ffcrate-cache and conversion key |

## انقل الوظيفة

تطابق الـ URL، وصاحب المسكن، ومفتاح المخبأ، وعقد الإلغاء، والتصرف في الصور، وتوصيل الموارد، والتأشيرة إلى ffcrate-assets و ffcrate-cache.

### الحمولة، والحائز، والسطح

حدد حجم وتراجع وتصرفات الاستجابة المتقادمة عندما تعيد استخدام الخط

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

Quickly change the source twice and comparison the final picture.

[مرجع المثال](/ar/components/image/)

### النقدية والتحولات

ضعي جدولاً/مزيداً وتحويلاً للهوية في المفتاح ضعي ميزانيتك كهوت الذاكرة إلى حجم مُزدحم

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

تحقق من اثنين من المتغيرات من نفس URL عندما كنت تدفع بها.

## تحقّق من النتيجة

تحقق من إعادة استخدام الخلايا عندما تهتز بسرعة، وتثبت حجم الصورة، وتستكمل المخبأ المتضرر.

## ما يدعمه FFCrate

نسق الخفض والصورة التدريجية والصور المتحركة تحقق من الهدف

[توثيق FFCrate](/ar/api/#ffcrate-cache) · [المصدر الرئيسي](https://github.com/SDWebImage/SDWebImage)
