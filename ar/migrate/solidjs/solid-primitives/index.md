# FFCrate

المكتبة: تحتاج إلى مكيّف

580 1 نجوم جيت هوب في 2026-12-04. [مصدر المؤشر](https://github.com/solidjs-community/solid-primitives)

## مطابقة واجهات API

| في المشروع الأصلي | In the FFCrate |
| --- | --- |
| `createResizeObserver, createElementSize` | `use_dimensions, use_viewport` |
| `makeEventListener, makePersisted, createRoot` | use_effect, cleanup and store |

## انقل الوظيفة

حددوا البدائيات المستخدمة، فالاشتراكات ومتعهدي الشبكات يتواصلون مع مالك المشهد، والحساب النظيف ينتقل إلى المذكرة.

### جيم - خصائص القياس واستعادة القدرة

وللاطلاع على مخططات النوافذ، استخدم قياس مكان العمل، وراقب أبعاد العنصر في المخطط المناسب للمضيف.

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

Change the size of the window twice and check the compact mode.

[مرجع المثال](/ar/libraries/hooks/#api)

### التخزين والمناسبات والنطاق

قومي باختيار البدائيات التي تريدينها وحركي الاشتراك إلى جانب التنظيف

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

Remove the component and repeat the external event.

[مرجع المثال](/ar/libraries/hooks/#api)

## تحقّق من النتيجة

تحقق من التنظيف عندما يغادر الطريق، إعادة الاشتراك والسلوك في الـ إس إس إس إس إس إس إس إس إس إس إس إس إس إس إس إس إس إس إس

## ما يدعمه FFCrate

المصادر المرتبطة بالمبادرة التطبيقية للمصفوفين، والتحقق من الجهة المضيفة والنقل بصورة منفصلة.

[توثيق FFCrate](/ar/libraries/hooks/) · [المصدر الرئيسي](https://primitives.solidjs.community/)
