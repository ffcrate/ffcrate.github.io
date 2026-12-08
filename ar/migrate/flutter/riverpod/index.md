# Riverpod ⁇ FFCrate

المكتبة؛ التغطية الجزئية

437 7 نجوم جيت هوب في 2026-12-04. [مصدر المؤشر](https://github.com/rrousselGit/riverpod)

## مطابقة واجهات API

| في المشروع الأصلي | In the FFCrate |
| --- | --- |
| `ProviderScope, ref.watch, overrides` | الخدمات، use_service، الاشتراك |
| `FutureProvider.family, AsyncValue, autoDispose` | ResourceResult ⁇ , Key ID and Cancellation |

## انقل الوظيفة

نقل مقدمي الخدمات والمخازن إلى شركات خدمات البريد الإلكتروني: AsyncValue save as enum states, family as map by parameters, autoDispose as the owner closing the task in cleanup.

### مقدِّم الخدمات ونطاقها وتجاوزها

نقل مصانع الخدمات إلى المناطق الجذرية والمناطق المحورة.

`services.rs`

```rust
use ffcrate::{Node, hooks::Scope, view};
use std::rc::Rc;

struct WorkspaceName(&'static str);

fn workspace(cx: &mut Scope<'_>) -> Node {
    let label = cx
        .use_service::<WorkspaceName>()
        .map_or("Personal", |name| name.0);
    view! { <Text text={label} /> }
}

fn project(cx: &mut Scope<'_>) -> Node {
    cx.provide_services(
        |services| services.insert(Rc::new(WorkspaceName("Design"))),
        |cx| cx.child("workspace", workspace),
    )
}
```

**التحقّق من التغييرات**

يستعاض عن عبارة: API في منطقة واحدة وانظر إلى حالة الجيران

[مرجع المثال](/ar/libraries/hooks/#api)

### AsyncValue, families and autoDispose

(ب) نقل الحمولة/البيانات/النقل كولايات منفصلة، وينشئ البارامترات المتغيرة مفتاحاً جديداً للاستفسار؛ وينظم عملية التنظيف عند الإلغاء.

`suspense.rs`

```rust
use ffcrate::{Node, Resource, component, view};

#[component]
fn order(resource: &Resource<Result<String, String>>) -> Node {
    view! {
        <Suspense fallback={<Text>Loading order...</Text>}>
            {order_result(resource.read()?.as_ref())}
        </Suspense>
    }
}

fn order_result(result: &Result<String, String>) -> Node {
    result.as_ref().map_or_else(
        |error| view! { <Text class="text-danger">{error}</Text> },
        |title| view! { <Heading level={1}>{title}</Heading> },
    )
}
```

**التحقّق من التغييرات**

إجازات خلال المستقبل وتدخل إلى حالة أخرى ذات إطار جديد.

## تحقّق من النتيجة

تحقق من تجاوز الاختبار، وإلغاء الرعاية، وقطعة من موقعين، ومقدم آخر المستجدات عند العودة.

## ما يدعمه FFCrate

ولا يُبنى تلقائياً رسم بياني وجيل ريفر بود المشترك.

[توثيق FFCrate](/ar/libraries/hooks/) · [المصدر الرئيسي](https://riverpod.dev/docs/introduction/getting_started)
