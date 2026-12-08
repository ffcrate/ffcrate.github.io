# Expo AuthSession ⁇ FFCrate

المكتبة؛ يمكن نقلها

838 826 2 نانوغرام/غرامة؛ تنزيلات مستهلكة من أجل 2026-11-26 - 2026-12-02. [مصدر المؤشر](https://api.npmjs.org/downloads/point/2026-11-26:2026-12-02/expo-auth-session)

## مطابقة واجهات API

| في المشروع الأصلي | In the FFCrate |
| --- | --- |
| `useAuthRequest, makeRedirectUri` | Sessions::begin, Client, registered URL |
| `promptAsync result, code verifier, redirect` | `Sessions::complete, Completion, exchange_form` |

## انقل الوظيفة

Retch callback and code exchange on the existing backend, configure redirect URI, PKCE and state in the ffcrate-auth-session, register deep link and persistent one-shot returns.

### وضع الطلبات ومصفوفات الطلب

(ب) وضع برنامج إعادة توجيه برنامج &quot; URI &quot; و &quot; OAuth &quot; على انفراد للمنبر، وإدارة دورة &quot; بروزر &quot; كقدرة على النظام.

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

تحقق من URLs على المضيفين المستهدفين وإلغاء سجل المستخدم.

### State, PKCE and Cold Return

تحقق من الدورة الأولى والفترة الزمنية، وتبادل الرمز بشكل منفصل، ووفر إعادة الاتصال المجهزة كما هو مستهلك بالفعل.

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

إعادة تكرار، مقارنة الحالة الخاطئة والوقت المنتهي من الحياة.

## تحقّق من النتيجة

تحقق من الغاء الوضع غير الصحيح، إعادة الاتصال بعد إعادة التشغيل و المسار الصحيح من المصفح

## ما يدعمه FFCrate

ويظل مقدم الطلب وتبادل الرمز الخاص بالزاوية خاضعين لعقد الطلب.

[توثيق FFCrate](/ar/api/#ffcrate-auth-session) · [المصدر الرئيسي](https://docs.expo.dev/versions/latest/sdk/auth-session/)
