# Expo Camera ⁇ FFCrate

المكتبة؛ التغطية الجزئية

4957,664 npm ; expo-camera downloads for 2026-11-26 — 2026-12-02. [مصدر المؤشر](https://api.npmjs.org/downloads/point/2026-11-26:2026-12-02/expo-camera)

## مطابقة واجهات API

| في المشروع الأصلي | In the FFCrate |
| --- | --- |
| `CameraView, useCameraPermissions` | Camera::open, surface key |
| `onBarcodeScanned, takePictureAsync` | Camera::scan and media::camera |

## انقل الوظيفة

نقل مسار الكاميرا إلى مشهد منفصل عن طريق التصويب، وتحديداً ما قبل العرض، ووضع الملحق/الفصل، والاشتراك في المسح الضوئي، والصور المفصّلة، والتسجيل، والإطارات المعالجةية باعتبارها سمات قائمة بذاتها.

### آلة تصوير وحل ونوافذ مبنية

تعيين هوية دائمة لإحدى الحالات السطحية، وتجهيز القرار بمعزل عن وجود الكاميرا وإغلاق المورد عند المغادرة.

**Исходная интеграция**

```tsx
import { CameraView, useCameraPermissions } from "expo-camera";
import { Button } from "react-native";

export function Scanner({ scan }: { scan: (data: string) => void }) {
  const [permission, ask] = useCameraPermissions();
  if (!permission?.granted) return <Button title="Enable camera" onPress={ask} />;
  return <CameraView facing="back" barcodeScannerSettings={{ barcodeTypes: ["qr"] }}
    onBarcodeScanned={event => scan(event.data)} />;
}
```

**API FFCrate для переноса**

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

افتح الكاميرا، واترك المشهد واحرص على أن يكون المورد حراً

### Barcodes, photo and processing

لجهاز المسح، اختاروا فريق "باركود فورمات" المدعوم، صور ومسحوا اعادة حمولات مختلفة، يمكنك إبطالها بواسطة هويات العمل.

**التحقّق من التغييرات**

Recognise one QR and confirm that the reshot does not trigger the action twice.

## تحقّق من النتيجة

رفض الإذن، وإعادة تشغيل النافذة، وتحويل الجهاز والتحقق من كل شائكة مطلوبة.

## ما يدعمه FFCrate

ويتوقف اختيار نماذج التسجيل والكاميرا على نظام المراقبة الجوية، ونسخة الأجهزة، والواجهة البينية المتاحة.

[توثيق FFCrate](/ar/api/#ffcrate-media) · [المصدر الرئيسي](https://docs.expo.dev/versions/latest/sdk/camera/)
