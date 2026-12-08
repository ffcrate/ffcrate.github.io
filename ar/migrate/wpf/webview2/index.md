# Microsoft Edge WebView2 ⁇ FFCrate

SDK ; Needs an adapter

## مطابقة واجهات API

| في المشروع الأصلي | In the FFCrate |
| --- | --- |
| `CoreWebView2, Source, NavigationStarting` | `ffcrate-webview, allowlist origin` |
| `WebMessageReceived, PostWebMessageAsJson` | جسر ويبفيو وحمولة الدفع المطبعة |

## انقل الوظيفة

(ب) نقل FFI إلى موقع ويبفيو2، المنشأ، النصوص المحقنة، وخياطة الرسالة إلى طبقة الكيماويات التطبيقية، وعند إدراجها في FFCrate، يمكن من المعالم المناسبة.

### عدد صفحات البناء والأصل

(أ) التحقق من تشكيلة الموقع الشبكي &quot; ويب &quot; وإتاحة الوقت على مدار الساعة على الموقع الشبكي Windows.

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

Compare permissioned address, unknown redirect, and lack of component.

### الرسائل والأفرقة المحلية

وفر التحقق من المصدر من الرسالة قبل التزيين، ويضاف الفشل في الطلب غير المعروف إلى مجموعة الإجراءات المطبعة.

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

Reject the event from someone else’s origin and send a staff response to the UI.

## تحقّق من النتيجة

تحقق من ملف المستخدمين الجديد، واسم الإسم (يورل)، و الوظائف المتقاطعة، و لا تتعامل مع وقت التشغيل.

## ما يدعمه FFCrate

ويب فيو2 يستخدم بيئة النظام على Windows- لا يشمل المصفح الكامل في FFCrate ثنائي

[توثيق FFCrate](/ar/api/#ffcrate-webview) · [المصدر الرئيسي](https://learn.microsoft.com/en-us/microsoft-edge/webview2/)
