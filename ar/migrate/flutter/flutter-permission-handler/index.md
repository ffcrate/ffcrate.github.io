# FFCrate

المكتبة؛ التغطية الجزئية

174 2 نجوم جيت هوب في 2026-12-04. [مصدر المؤشر](https://github.com/Baseflow/flutter-permission-handler)

## مطابقة واجهات API

| في المشروع الأصلي | In the FFCrate |
| --- | --- |
| `Permission.status, request, permanentlyDenied` | النتائج والقدرات المطبعة |
| `openAppSettings, manifest keys` | بـاء - عمليات البناء وتحديث الوضع المضيف |

## انقل الوظيفة

(ج) مقارنة أنواع التصاريح بالصور والطلبات من خلال مجموعة نظام FFCrate، ووضع نصوص المبررات والإعلانات في سياقات كل طلب.

### الحالة والتحقق والتحقيق

التمييز بين توافر القرار والعملية والحاجة إلى اتخاذ إجراءات في سياقات العمليات التنفيذية، ويتفق الوضع المضيف مع الواجهة البينية.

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

Simulate denied, unavailable, and repeated requests.

### Manifesto and return from settings

تفقد الإعلانات الإجبارية وتعيد قراءة الوضع عند عودتك، ألغي الملاحظة عندما تحذف الشاشة

`use_effect.rs`

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn editor(cx: &mut Scope<'_>) -> Node {
    let field = use_element_ref();
    use_effect((), move |commands| {
        field.focus(commands);
        None
    });
    view! { <Input reference={field} placeholder="Draft" /> }
}
```

**التحقّق من التغييرات**

غيّر القرار في البيئات والعودة إلى الشكل.

[مرجع المثال](/ar/libraries/hooks/#api)

## تحقّق من النتيجة

تحقق من الطلب الأول، والاختيار، والقيد في الدخول، وإعادة الدخول بعد تغيير الإذن في البيئات.

## ما يدعمه FFCrate

الحقوق تعتمد على نسخة المضيف و الـ (إس) تحقق من النظام الذي تحتاجه

[توثيق FFCrate](/ar/api/#ffcrate-system) · [المصدر الرئيسي](https://pub.dev/packages/permission_handler)
