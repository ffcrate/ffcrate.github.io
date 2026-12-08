# FFCrate

المكتبة؛ التغطية الجزئية

16,017 GitHub stars at 2026-12-04. [مصدر المؤشر](https://github.com/react-native-maps/react-native-maps)

## مطابقة واجهات API

| في المشروع الأصلي | In the FFCrate |
| --- | --- |
| `MapView, Region, Marker` | نموذج الكاميرا، ffcrate-maps، بطاقة تعريفية |
| `urlTile, providers, overlay` | مصدر الغراب والكاتشي |

## انقل الوظيفة

الإحداثيات ذات الضوء العالي، وضع الكاميرات والعلامات، بالنسبة للبلاط، استخدام ffcrate-maps، والحصول على الطرق والتوقيعات من مزودكم المختار من خلال API المتسق.

### التنسيق والمنطقة والعلامات

فصل موقع الجهاز من منطقة الخريطة، وحول الإحداثيات، وتعهد خطوط العرض، وطول الخط، وتركيب القواعد.

`location.rs`

```rust
use ffcrate::system::{Location, LocationOptions, Reply, Request, stop_location};

fn start_tracking() -> Request {
    LocationOptions::default().watch(51, 2_000)
}

fn coordinates(reply: &Reply) -> Option<(f64, f64)> {
    let location = Location::from_reply(reply)?;
    Some((location.latitude, location.longitude))
}

fn stop_tracking() -> Request {
    stop_location(52)
}
```

**التحقّق من التغييرات**

Separately check for prohibited geolocation and no network at an already known position.

### الطحالب والكاتشي ومقدم الخدمات

(ب) تحديد المفتاح (المقدم، ز، س، ي) والميزانية: إذا كان السيناريو الأولي يتوقف على التجميع أو المسار أو النواقل، وفره على جانب نظام الأفضليات المعمم إلى الميناء.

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

Compare scale, attribution, and behavior in antimeridian.

## تحقّق من النتيجة

تحقق من رسم الخرائط على حدود خط الطول، وتجميع البلاط، واللفتات، وتسوية الموقع الجغرافي، وصلاحية الخريطة.

## ما يدعمه FFCrate

هناك القليل من الأشياء المجهولة التي تستخدمها (ماكيت) و(غوغل) و(أساليب ناقلات) و(الطرق والتجميع) يتم فحصها بشكل منفصل

[توثيق FFCrate](/ar/api/#ffcrate-maps) · [المصدر الرئيسي](https://github.com/react-native-maps/react-native-maps)
