# Expo SecureStore ⁇ FFCrate

المكتبة؛ التغطية الجزئية

12,116,240 npm ; expo-secure-store downloads for 2026-11-26 — 2026-12-02. [مصدر المؤشر](https://api.npmjs.org/downloads/point/2026-11-26:2026-12-02/expo-secure-store)

## مطابقة واجهات API

| في المشروع الأصلي | In the FFCrate |
| --- | --- |
| `setItemAsync, requireAuthentication` | ffcrate-secrets and local authorization |
| `keychainService, access groups, backup` | نقل في مرفق تخزين مأذون به |

## انقل الوظيفة

نقل الأسماء المنطقية والحدود الرئيسية إلى ffcrate-secrets- بالنسبة للقيود القديمة، تنظيم هجرة يمكن التحقق منها في صيغة لها نفس إمكانية الوصول إلى كيشاين أو كيستوير.

### مفاتيح سياسة الوصول

مكان تطابق الاسم، مفتاح، ومضيف، تحقق من مدى توافر خزنة النظام وإعادة تأويل العقود.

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

check for inaccessible vault, biometrics cancellation, and key removal.

### تحويل بين نسخ مخزن المفاتيح/المحل الرئيسي

تصدير النسخة فقط وعلامة الوضع حرك الأسرار من خلال الداخل API في التطبيق مع الوصول الصحيح أو طلب العودة.

`versioned_import.rs`

```rust
use std::collections::BTreeMap;

#[derive(Default, Debug, PartialEq, Eq)]
struct Preferences {
    compact: bool,
    limit: u32,
}

fn read_export(fields: &BTreeMap<String, String>) -> Result<Preferences, &'static str> {
    if fields.get("version").map(String::as_str) != Some("1") {
        return Err("unsupported export version");
    }
    Ok(Preferences {
        compact: fields
            .get("compact")
            .ok_or("missing compact")?
            .parse()
            .map_err(|_| "invalid compact flag")?,
        limit: fields
            .get("limit")
            .ok_or("missing limit")?
            .parse()
            .map_err(|_| "invalid page limit")?,
    })
}
```

**التحقّق من التغييرات**

تحقق من التحديث مع الدورة الموفرة والرفض بمفتاح غير متاح.

## تحقّق من النتيجة

تحقق من إعادة تركيب، تحديث، تغيير المقاييس الحيوية، وعدم تصدير الأسرار إلى التخزين التقليدي.

## ما يدعمه FFCrate

مجموعات كيشاين Android ويتوقف اسم المستعارين على هوية التطبيق، ولا يعد المصفوفون بنفس النموذج الأمني.

[توثيق FFCrate](/ar/api/#ffcrate-secrets) · [المصدر الرئيسي](https://docs.expo.dev/versions/latest/sdk/securestore/)
