# Koin ⁇ FFCrate

المكتبة؛ يمكن نقلها

10,032 GitHub stars at 2026-12-04. [مصدر المؤشر](https://github.com/InsertKoinIO/koin)

## مطابقة واجهات API

| في المشروع الأصلي | In the FFCrate |
| --- | --- |
| `module, single, factory` | الخدمات والمواصفات وملاك الأعمار |
| `main scope, scoped, test module` | توفير الخدمات والتجهيزات المعزولة |

## انقل الوظيفة

Compare single/factory/scope. Use Services::scope للتجاوز و مصمميك للمصانع مرة واحدة، حددوا تركيبة العملية و المعالين

### الطرائق والعاليات المطبوعة

تطابق الواجهة البينية في كوتلين مع Rust بالنسبة لمصنع، يخلق بشكل صريح غرضاً عندما تبني النطاق المنشود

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

يستعاض عن المكيّف في منطقة الاختبار والعودة إلى الأصل.

[مرجع المثال](/ar/libraries/hooks/#api)

### الحالات والاختبارات النطاق

The area of the screen through provide_services contains only local changes, the rest of the anchors are inherited.

**التحقّق من التغييرات**

تحققي من ذلك بعد مغادرة المنطقة ستعود الخدمة الأصلية

[مرجع المثال](/ar/libraries/hooks/#api)

## تحقّق من النتيجة

تحققي من حالة مختلفة لـ نوافذين، وتجاوزي شجرة البنت، ولا يوجد كتلة دوكية في البداية.

## ما يدعمه FFCrate

مسح السيارات و دورة حياة الحاويات كوين ليست قابلة للنقل.

[توثيق FFCrate](/ar/guides/architecture/) · [المصدر الرئيسي](https://insert-koin.io/docs/reference/introduction/)
