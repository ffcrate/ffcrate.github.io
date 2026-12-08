# Expo Notifications ⁇ FFCrate

المكتبة؛ التغطية الجزئية

(132 185 10 نانوغراماً) - تنزيلات شروحية من 2026-11-26 - 2026-12-02. [مصدر المؤشر](https://api.npmjs.org/downloads/point/2026-11-26:2026-12-02/expo-notifications)

## مطابقة واجهات API

| في المشروع الأصلي | In the FFCrate |
| --- | --- |
| `requestPermissionsAsync, Android channels` | ffcrate-notifications, host permissions |
| `notification response, data.url` | الأعماق والرسائل المصدقة |

## انقل الوظيفة

)أ( تطابق الإخطارات المحلية والاشتراكات وفئات العمل والطرق من الحمولة، وفيما يتعلق بالتوصيل عن بُعد، تختار كل جهة من الجهات التي تستضيفها وتُحدِّث قوائم الجرد على الخادم.

### الصلاحيات والقنوات

اربط القناة، الأذن، والتجهيز للاختيار إلى مكتب العمليات الخاص، تحقق من دخول منصة البيان.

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

On a clean setup, reject the resolution, then check the repeat.

### الإخطار الافتتاحي والتحميل

قم بتفسير الحمولة إلى العمل على النطاقات تحقق من الوضع قبل التطبيق و العملية في بداية البرد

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

Re-delivery the same event and check for no duplication.

## تحقّق من النتيجة

تحقق من القرار، تحديث المعلومات، نقر بعد بداية باردة وقمع مزدوج.

## ما يدعمه FFCrate

دائرة البريد الالكتروني وتلقيه API ليست جزءاً من FFCrate SDK- تتطلب شبكات البرامج المواضيعية وشبكة &quot; ويب بوش &quot; تشكيلة خواديم.

[توثيق FFCrate](/ar/api/#ffcrate-notifications) · [المصدر الرئيسي](https://docs.expo.dev/versions/latest/sdk/notifications/)
