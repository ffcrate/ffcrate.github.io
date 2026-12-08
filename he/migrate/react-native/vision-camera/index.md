# FFCrate

ארכיון תגיות: Partial Cover

9676 כוכבי GitHub ב 2026-12-04. [מקור אינדיקטור](https://github.com/margelo/react-native-vision-camera)

## מיפוי ממשקים

| בטיוטה המקורית | FFCrate |
| --- | --- |
| `Camera, useCameraDevice, useCameraPermission` | `Camera, Facing, Request/Reply` |
| `CodeScanner, FrameProcessor, isActive` | Camera::Scan או Native Frame Fiter |

## הסבת התכונה

השווה את המצלמה, פני השטח הבנויים, את ההחלטה ואת פורמט הסריקה.התחל עם המצלמה, ולאחר מכן לקחת את מסגרות ולהעביר את נתוני הניתוח בדרך המתאימה.

### המונחים: face and permissions

לפתח את מפתח המצלמה ולפתוח אותו רק לאחר פתרון חיובי.סגור אותו כאשר אתה עוזב את הדף.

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

אישור, שינוי מצלמה וכניסה חוזרת.

### מעבדי סורק ומסגרת

לתרגם את הסריקה לפורמטים הנתמכות.ליישם חוזה יליד נפרד עם תקציב מסגרת למעבדי המסגרת שלך.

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

**בדיקת השינויים**

בדוק עבור תווית מטושטשת ונכון ולא אירועים לאחר הסגירה.

## בדקו את התוצאה

בדוק את השינוי של אוריינטציה, סירוב של רשות, ברקודים נתמך, שחרור מצלמה וגליגה בו זמנית.

## במה FFCrate תומך

מערכת Codecs, פורמטי ברקוד והגדרות המכשיר תלויים בתוספים מעבדי מסגרת VisionCamera ו- ML תוספות מועברות בנפרד.

[תיעוד FFCrate](/he/api/#ffcrate-media) · [מקור ראשוני](https://visioncamera.margelo.com/docs)
