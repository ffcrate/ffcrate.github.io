# FFCrate

ארכיון תגיות: Partial Cover

4,957,664 npm) הורדו מ- 2026-11 - 2026-1202-02-[מקור אינדיקטור](https://api.npmjs.org/downloads/point/2026-11-26:2026-12-02/expo-camera)

## מיפוי ממשקים

| בטיוטה המקורית | FFCrate |
| --- | --- |
| `CameraView, useCameraPermissions` | Camera::open, פני השטח מפתח |
| `onBarcodeScanned, takePictureAsync` | Camera::scan ו- media::camera |

## הסבת התכונה

העבר את מסלול המצלמה לסצינה נפרדת עם החלטה, תצוגה מקדימה באינטרנט, נספח / סטטוס ומנוי סריקה. בנפרד תמונות, הקלטות ומסגרות עיבוד כתכונות עמידה.

### מצלמה, פתרון וחלון מובנה

לחתום על מזהה קבוע במקרה אחד של פני השטח. לעבד את ההחלטה בנפרד מהנוכחות של המצלמה לסגור את המשאב בעת יציאה.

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

**בדיקת השינויים**

פותח את המצלמה, לעזוב את הסצנה ולוודא שהמשאב חופשי.

### Barcodes, תמונה ועיבוד

עבור הסורק, בחר את BarcodeFormat הנתמכת Photo וסריקה להחזיר מטענים שונים, אתה יכול לגוון אותם עם תעודות זהות פעולה.

**בדיקת השינויים**

מכיר את QR אחד, ומאשר כי צילום אינו מעורר את הפעולה פעמיים.

## בדקו את התוצאה

סירוב הרשאות, שחזור החלון, להפוך את המכשיר ולבדוק כל ברקוד נדרש.

## במה FFCrate תומך

הבחירה של מצבי הקלטה והמצלמה תלויה ב- OS, בגרסת המכשיר ובממשק הזמין.

[תיעוד FFCrate](/he/api/#ffcrate-media) · [מקור ראשוני](https://docs.expo.dev/versions/latest/sdk/camera/)
