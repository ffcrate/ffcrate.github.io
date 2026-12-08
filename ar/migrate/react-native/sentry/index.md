# Sentry ⁇ FFCrate

المكتبة؛ التغطية الجزئية

1,828 GitHub · Sentry for React Native stars at 2026-12-04. [مصدر المؤشر](https://github.com/getsentry/sentry-react-native)

## مطابقة واجهات API

| في المشروع الأصلي | In the FFCrate |
| --- | --- |
| `breadcrumbs, release, environment` | اليومية، جمعيات البيانات الوصفية والحدود التصديرية |
| `captureException, beforeSend, symbolication` | التقارير المحلية والمرشحين والحدود التصديرية |

## انقل الوظيفة

نقل الطبول الخليعة وبناء الهوية إلى يومية الأمم المتحدة المحلية، مما يتيح دفع الرسوم اللازمة لمناسبات المنبر المنشودة، والرمزية التصديرية والخدمية تربطها حدود المنتج.

### المناسبات والمجلة والنسخة

(ج) تحديد مخطط الحدث المحلي وطريقة الترميز وفقاً للنسخة، وترك التجميع والإخطارات في إطار التكامل مع الخدمة المختارة.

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

تأكد من أن السجل من النسخة الجديدة مطابق للبناء المرغوب فيه.

### الأخطاء والخصوصية والتفريغ

توفير نوع الحدث، والوضع، والربط البناءي المتاح، والقيم القائمة قبل التسجيل والإرسال بموجب عقد صريح.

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

Create a test glitch, pick up the report after the restart, and comparison the camouflage fields.

## تحقّق من النتيجة

سجل الهبوط في عملية الاختبار، تحقق من استعادة السجل وتطابق رموز نسخة البناء.

## ما يدعمه FFCrate

FFCrate وله تشخيصات محلية، ولا يزال التجميع والتوزيع والتتبع بين الخدمات هو المخزن الخارجي.

[توثيق FFCrate](/ar/api/#ffcrate-diagnostics) · [المصدر الرئيسي](https://docs.sentry.io/platforms/react-native/)
