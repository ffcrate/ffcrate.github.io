# أوامر تاوري / ويبيفيو ⁇ FFCrate

APIs and Standards Need a Adapter

113,498 GitHub · Tauri stars at 2026-12-04. [مصدر المؤشر](https://github.com/tauri-apps/tauri)

## مطابقة واجهات API

| في المشروع الأصلي | In the FFCrate |
| --- | --- |
| `invoke, command, tauri::State` | الفريق والخدمات الواضحة |
| `WebviewWindow, capabilities` | `WindowSpec, ffcrate-webview, system Request` |

## انقل الوظيفة

انفصلوا عن النافذة، والاحتجاج، والمنشأ، ومعالجي الممرات، واتركوا صفحة معزولة لنظام ويبفيو، وخلقوا بروتوكولاً مستنسخاً للرسالة.

### Invoke, Team Types and State

حافظ على مجموعة ضيقة من الرسائل المسموح بها، ونفذ خدمات Rust من الجهة المضيفة، وتحقق من تسلسل شبكة ويب فيو على الحدود.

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

Reject arbitrary payload and perform regular.

### وصلات بينية على الشبكة العالمية ونظامها

افتحي الشاشة مع شجرة Rust الجاهزة الصنع في مضيف الـ يو آي، وبقية الـ ويبفيو، تصادرين الحقوق والرسائل حسب المنشأ.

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

تحقق من طلب عملية غير معروفة والنافذة بدون القدرة المطلوبة.

## تحقّق من النتيجة

تحقق من الأوريجين المحظور القيادة غير المعروفة و إغلاق موقع (ويفيو) عندما تطلب ذلك

## ما يدعمه FFCrate

ولا تستورد قدرات التاوري والاحتجاج بشركة ABI. Windows بناء شبكة ويب فيو2 يحتاج إلى بيئة نظامية مدعومة.

[توثيق FFCrate](/ar/api/#ffcrate-webview) · [المصدر الرئيسي](https://v2.tauri.app/concept/architecture/)
