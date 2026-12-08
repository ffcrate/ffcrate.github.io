# VueUse ⁇ FFCrate

المكتبة: تحتاج إلى مكيّف

22,403 نجوم جيت هوب في 2026-12-04 [مصدر المؤشر](https://github.com/vueuse/vueuse)

## مطابقة واجهات API

| في المشروع الأصلي | In the FFCrate |
| --- | --- |
| `useWindowSize, useElementSize, useMediaQuery` | use_dimensions, use_viewport, host measures |
| `useEventListener, useStorage, useDebounceFn` | use_effect, store, application timer |

## انقل الوظيفة

(ب) تركيبات مركبة في الاشتراك في استضافة، وحسابات، وقدرات على المصفوفين فقط، ومقابل كل مستخدم من محرري المغامرات/مخزنات الاستخدامات/معدة الاستخدام، وسأل المالك، والتنفيذ، والتراجع.

### النافذة والمنظر والقياسات

وبالنسبة للحلول المتعلقة بأماكن العمل، فإن استخدام أحجام النوافذ، ولسمات وسائط الإعلام المصففة، يوفر مكيفاً منفصلاً.

`use_dimensions.rs`

```rust
#[cfg(all(feature = "dimensions", feature = "orientation"))]
fn window_size(cx: &mut ffcrate::hooks::Scope<'_>) -> ffcrate::Node {
    let width = cx
        .use_dimensions()
        .map_or(0.0, |size| size.content().width());
    let status = if width >= 700.0 { "Wide" } else { "Compact" };
    ffcrate::view! { <Text text={status} /> }
}
```

**التحقّق من التغييرات**

تحقق من العد التنازلي بدون حجم سلبي وسطي

[مرجع المثال](/ar/libraries/hooks/#api)

### وسائط الإعلام والأحداث والتنظيف

نقل مركبتك إلى حياتهم سجل الأحداث من خلال التنظيف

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

أغلقي الشاشة قبل أن يتم تشغيل جهاز التوقيت وتحققي من عدم تأثيرها

[مرجع المثال](/ar/libraries/hooks/#api)

## تحقّق من النتيجة

تحقق من الاشتراك في إعادة الدخول، التنظيف، الSR بدون أجسام نافذة، وأجهزة غير معروفة.

## ما يدعمه FFCrate

وتُطابق مرافق استخدام الصور بشكل فردي مع خطاف أو نموذج نظامي أو شفرة ملكية.

[توثيق FFCrate](/ar/libraries/hooks/) · [المصدر الرئيسي](https://vueuse.org/guide/)
