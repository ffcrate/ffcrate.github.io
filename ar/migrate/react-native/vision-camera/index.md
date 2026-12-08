# VisionCamera ⁇ FFCrate

المكتبة؛ التغطية الجزئية

9.676 نجوم جيت هوب في 2026-12-04 [مصدر المؤشر](https://github.com/margelo/react-native-vision-camera)

## مطابقة واجهات API

| في المشروع الأصلي | In the FFCrate |
| --- | --- |
| `Camera, useCameraDevice, useCameraPermission` | `Camera, Facing, Request/Reply` |
| `CodeScanner, FrameProcessor, isActive` | Camera::Scan or Native Frame Adapter |

## انقل الوظيفة

قارن الكاميرا والسطح المبني وشكل القرار والمسح الضوئي، وابدأ بالكاميرا، ثم خذ الإطارات وأرسل البيانات التحليلية في المسار المحلي المناسب.

### استعراض الحالة، والوقوف، والإذن

اثبتي مفتاح الكاميرا و افتحيه فقط بعد حل ايجابي أغلقيه عندما تغادرين الصفحة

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

Revoke permission, change camera, and repeat entry.

### Scanner and Frame Processors

ترجم الفحوصات إلى أشكال مدعمة تطبيق عقد محلي منفصل مع ميزانية إطارية لمجهزي الإطار الخاص بك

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

تَحقّقُ لa غير واضح وصحيح و لا أحداثَ بعد إغلاقِ.

## تحقّق من النتيجة

تحقق من تغيير التوجه، ورفض الترخيص، ودعم الشواذ، وإطلاق الكاميرا، والتمشيط المتزامن.

## ما يدعمه FFCrate

وتتوقف مجموعة الشفرة وصيغ الشفرات والأجهزة على الجهة المضيفة.

[توثيق FFCrate](/ar/api/#ffcrate-media) · [المصدر الرئيسي](https://visioncamera.margelo.com/docs)
