# Dagger / Hilt ⁇ FFCrate

المكتبة: تحتاج إلى مكيّف

689 17 غيت هوب نجوم الخنجر في 2026-12-04 [مصدر المؤشر](https://github.com/google/dagger)

## مطابقة واجهات API

| في المشروع الأصلي | In the FFCrate |
| --- | --- |
| `@Module, @Binds, @Qualifier` | الخدمات، وخصائص Rust أو نوع جديد |
| `@AndroidEntryPoint, @TestInstallIn` | التركيبة المضيفة وتوفير الخدمات |

## انقل الوظيفة

Translate module/bindings, scoped singletons and qualifiers into constructors and typed Services. Android (ج) عوامل الاعتماد على جسر العمل/مخازن الخدمات.

### الملزمات والنطاقات والمواصفات

تخفيض الملزمة Rust- نوع، وتقسيم الحالات الغامضة بأنواع جديدة، وتحديد مجال التطبيق أو الشاشة.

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

ويُسمح بالعمل والاختبارات في مجال كل منها.

[مرجع المثال](/ar/libraries/hooks/#api)

### العناصر والاستعاضة عن الاختبارات

المضيف يخلق المنطقة الجذرية، الشاشة لا تحصل إلا على الموانئ المرغوبة، والاختبار يحل محل ميناء واحد من خلال نطاق البنت.

**التحقّق من التغييرات**

تشغيل المشهد مع خدمات لا يمكن الوصول إليها والتجهيز.

[مرجع المثال](/ar/libraries/hooks/#api)

## تحقّق من النتيجة

تحقق من تجاوز الإختبار، خطأ في الخدمة، نطاق النافذة المتعددة، وإعادة النشاط.

## ما يدعمه FFCrate

The annotations and the Dagger graph are not automatically compiled for Rust.

[توثيق FFCrate](/ar/guides/architecture/) · [المصدر الرئيسي](https://dagger.dev/hilt/)
