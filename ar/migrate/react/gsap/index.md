# GSAP ⁇ FFCrate

المكتبة؛ التغطية الجزئية

31,767 نجوم جيت هوب في 2026-12-04. [مصدر المؤشر](https://github.com/greensock/GSAP)

## مطابقة واجهات API

| في المشروع الأصلي | In the FFCrate |
| --- | --- |
| `gsap.to/fromTo, timeline, reverse` | التنقل والتوقيت وتسلسل المراحل |
| `context.revert, ScrollTrigger, matchMedia` | التمساح، المنظر، تأثير دورة الحياة |

## انقل الوظيفة

تخفيض الجدول الزمني للأطر الرئيسية، والتكرار، والمقابلات الزمنية: يستعاض عن قياسات إدارة الشؤون الإدارية بإحداثيات واضحة.

### الجدول الزمني، من إلى أخرى والإدارة

اخفضوا الخط الزمني إلى مواقع و تأخيرات وحددوا كيف يتم حساب البداية عندما تلغي أو تتراجعوا

`animation.rs`

```rust
use ffcrate::{Animate, ColorRole, Easing, Node, Transition, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let open = use_state(|| false);
    let toggle = on_press(|e| open.update(e, |value| !value));
    let width = if *open.get() { 210.0 } else { 42.0 };
    let motion = Transition::new(Animate::Width, 260).easing(Easing::EaseInOut);

    view! {
        <Column align={ffcrate::Align::Start} gap={12.0}>
            <Spacer key={31} width={width} height={40.0} radius={8.0}
                    background_role={ColorRole::Accent} transition={motion}/>
            <Button key={toggle} action={toggle} label="Expand / collapse"/>
        </Column>
    }
}
```

**التحقّق من التغييرات**

Restart the transition in the middle and make sure it is continuous.

[مرجع المثال](/ar/libraries/animation/)

### التنظيف والتنظيف

الربط بين التقدم المحرز في التعويض الفعلي: الاشتراكات والتقديرات واضحة عند الظروف غير المتصاعدة والمتغيرة.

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

Scroll down, resize and return to your previous position.

[مرجع المثال](/ar/libraries/hooks/#api)

## تحقّق من النتيجة

Compare seek, reverse, completion callbacks and frames on the same timeline with reduced motion.

## ما يدعمه FFCrate

وتحتاج المدافع التي تطلقها هذه الورقة إلى نقل منفصل.

[توثيق FFCrate](/ar/libraries/animation/) · [المصدر الرئيسي](https://gsap.com/docs/v3/)
