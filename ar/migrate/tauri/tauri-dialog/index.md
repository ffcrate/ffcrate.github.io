# Tauri Dialog ⁇ FFCrate

المكتبة؛ التغطية الجزئية

452 595 1 نانوغرام @tauri-apps/plugin-dialog downloads for 2026-11-26 — 2026-12-02. [مصدر المؤشر](https://api.npmjs.org/downloads/point/2026-11-26:2026-12-02/@tauri-apps/plugin-dialog)

## مطابقة واجهات API

| في المشروع الأصلي | In the FFCrate |
| --- | --- |
| `open, filters, directory` | ffcrate-pickers and typed Request |
| `save, ask, confirm` | ملتقط النظام، ديالوك، ملف مطور |

## انقل الوظيفة

فتح/إنقاذ، أنواع الوثائق، الاختيار المتعدد، ومصدر الملف المعياري، ربط الملف الناتج بالموقع من خلال النتيجة المطبعية.

### اختيار الملف الذي سيفتح

تحديد نوع الموارد المختارة والمرشحة حسب مكتب خدمات الرقابة الداخلية.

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

تحقق من اختيار المختارين في البلد المضيف وإلغائهم وعدم توافرهم.

### الحفظ والتأكيد

وفر اسماً واضحاً، وفحصاً للتمديد، وطلباً بديلاً.

`staged_file.rs`

```rust
use std::{fs, io, path::Path};

fn validate_and_publish(
    staged: &Path,
    destination: &Path,
    verify: impl FnOnce(&Path) -> io::Result<()>,
) -> io::Result<()> {
    verify(staged)?;
    fs::File::open(staged)?.sync_all()?;
    fs::rename(staged, destination)
}
```

**التحقّق من التغييرات**

تحقق من رفض الكتابة والادخار لملف لا يمكن الوصول إليه.

## تحقّق من النتيجة

تحقق من الإلغاء، واختيار ملفات متعددة، وتسجيل بعد اختيار المسار صراحة.

## ما يدعمه FFCrate

ويتوقف الوصول إلى الملفات والحصول على إذن النظام على المنصة.

[توثيق FFCrate](/ar/api/#ffcrate-pickers) · [المصدر الرئيسي](https://v2.tauri.app/plugin/dialog/)
