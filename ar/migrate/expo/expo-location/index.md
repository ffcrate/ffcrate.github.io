# Expo Location ⁇ FFCrate

المكتبة؛ التغطية الجزئية

4307,222 npm ; expo-location downloads for 2026-11-26 — 2026-12-02. [مصدر المؤشر](https://api.npmjs.org/downloads/point/2026-11-26:2026-12-02/expo-location)

## مطابقة واجهات API

| في المشروع الأصلي | In the FFCrate |
| --- | --- |
| `requestForegroundPermissionsAsync, getCurrentPositionAsync` | أماكن العمل وحقوق الرهائن |
| `watchPositionAsync, startLocationUpdatesAsync` | `LocationOptions::watch, stop_location` |

## انقل الوظيفة

الحصول على طاقة منفصلة، مراقبة سطحية، تصريحات، موقع معلومات أساسية، تجمّع جغرافي ffcrate-system للتصوير والمراقبة في الأرض، ترك الباقي للمكيّف الأصلي.

### الانبعاثات وبُعد واحد

حددي الإذن قبل أن تتصلي بالمكان، فكي رفض المستخدم من خدمة غير متاحة.

`system_capability.rs`

```rust
use ffcrate::system::{Operation, Reply, Request, Status};

fn capabilities(action_id: u64) -> Request {
    Request::capabilities(action_id)
}

fn result(encoded: &str, operation: Operation) -> Result<bool, String> {
    let reply = Reply::decode(encoded).ok_or("Invalid host reply")?;
    if reply.status != Status::Ready {
        return Err(reply
            .message()
            .unwrap_or("Operation unavailable")
            .to_owned());
    }
    Ok(reply.supports(operation))
}
```

**التحقّق من التغييرات**

تحقق من الموقع الجغرافي الدقيق والمحدود.

### المراقبة والخلفية

اربط المراقبة بالوقت المحدد.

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

يَبتعدُ عن الشاشةِ ويَتأكّدُ مُراقبَ الأرضَ مكتملَ.

## تحقّق من النتيجة

راجعوا الإذن، تحققوا من الإحداثيات التقريبية والدقة، وتعيدوا بعد بداية باردة وتوقفوا عن الاشتراك.

## ما يدعمه FFCrate

وتتطلب المعلومات الأساسية المتعلقة بالمواقع الجغرافية والملاحة الجغرافية والترسيب الجغرافي وحدة منفصلة.

[توثيق FFCrate](/ar/api/#ffcrate-system) · [المصدر الرئيسي](https://docs.expo.dev/versions/latest/sdk/location/)
