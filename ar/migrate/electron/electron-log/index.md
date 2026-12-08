# FFCrate

المكتبة؛ التغطية الجزئية

1,478 GitHub stars at 2026-12-04. [مصدر المؤشر](https://github.com/megahertz/electron-log)

## مطابقة واجهات API

| في المشروع الأصلي | In the FFCrate |
| --- | --- |
| `log.transports.file, log.level` | المجلة المحلية والرابطة |
| `main/renderer logs, scope` | التشخيصات المضيفة والصادرات المطبوعة |

## انقل الوظيفة

كتابة السياقات الخاصة بمجلة/مديرية، ومستويات الملفات والتناوب، ونقل أحداث دورة الحياة إلى يومية، وترك قيادة تشخيصية قابلة للقراءة من جانب المستعملين.

### المحاضر والمستويات والنسخة

:: تقليل الفئات والمجالات إلى الأحداث المنظمة - دمج المجال الصريح لربط المجلة بالشخصيات.

`release_input.rs`

```rust
use std::path::Path;

struct Release<'a> {
    platform: &'a str,
    version: &'a str,
    signed_bundle: &'a Path,
}

fn accept(manifest: &Release<'_>, expected_platform: &str) -> Result<(), &'static str> {
    if manifest.platform != expected_platform || manifest.version.is_empty() {
        return Err("release does not match the selected platform");
    }
    if !manifest.signed_bundle.is_file() {
        return Err("missing signed bundle");
    }
    Ok(())
}
```

**التحقّق من التغييرات**

Compare the new recording, reboot and artifact version.

### جيم - جمع التقرير وتصديره

تخزين النوافذ وعلامات العمليات في سجل، وإرسال الشحنة إلى قيادة واضحة بعد أن تم تلف الحقول.

`host_command.rs`

```rust
enum Command {
    OpenOrder(u64),
    Cancel,
}

fn decode(name: &str, payload: &str) -> Option<Command> {
    match name {
        "open-order" => Some(Command::OpenOrder(payload.parse().ok()?)),
        "cancel" if payload.is_empty() => Some(Command::Cancel),
        _ => None,
    }
}
```

**التحقّق من التغييرات**

تحقق من التقرير المحلي من نوافذين وتخفي حقول حساسة.

## تحقّق من النتيجة

تحقق من الحفاظ على آخر الأحداث بعد الحادث و عدم وجود أسرار في الحقول المصدرة

## ما يدعمه FFCrate

ولا يزال خادم التجميع والسياقات المتعلقة بقطع الأشجار في التطبيقات جزءا من الطلب.

[توثيق FFCrate](/ar/api/#ffcrate-diagnostics) · [المصدر الرئيسي](https://github.com/megahertz/electron-log)
