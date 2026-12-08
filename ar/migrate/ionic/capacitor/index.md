# Capacitor ⁇ FFCrate

UI-tulkit ; Need an adapter

17،215 نجوم جيت هوب في 2026-12-04. [مصدر المؤشر](https://github.com/ionic-team/capacitor)

## مطابقة واجهات API

| في المشروع الأصلي | In the FFCrate |
| --- | --- |
| `registerPlugin, Plugins, requestPermissions` | وحدة خدمات المشاريع، الطلب/الطلب |
| `addListener, capacitor.config, deep links` | `BuildProperties, host lifecycle, DeepLinks` |

## انقل الوظيفة

تفكيك البلوجينات من أجل الحصول على التصاريح والإخطارات والملفات وقدرات النظام، ولكل منهما اختيار مجموعة FFCrate أو على حدود محلية مصممة بدقة، وضبط المظاهر المضيفة.

### البلوغات والطلبات والأذون

بالنسبة لكل بلوجين، يهاجر الطريقة، ويحتاج إلى إذن، والسلوك دون التنفيذ.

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

دعوة الطريقة على الجهاز المدعوم والشبكة.

### الاتحاد والنشاط والأحداث

اربط الاشتراك بالنوافذ أو العملية والحدث الناتج عن ذلك لقيادة للمجالات، تحقق من الصلة العميقة ذات القاعدة الباردة.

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

سلم رسالة واحدة في بداية باردة ودفيئة.

## تحقّق من النتيجة

Replay permission denied, lack of capacity, return to foreground and historical deep link.

## ما يدعمه FFCrate

لا يركضون في محطة FFCrate.

[توثيق FFCrate](/ar/api/#ffcrate-system) · [المصدر الرئيسي](https://capacitorjs.com/docs)
