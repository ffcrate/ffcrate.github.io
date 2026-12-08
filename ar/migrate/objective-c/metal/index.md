# Metal ⁇ FFCrate

APIs and Standards Need a Adapter

## مطابقة واجهات API

| في المشروع الأصلي | In the FFCrate |
| --- | --- |
| `MTLDevice, CAMetalLayer, MTLTexture` | موارد قائمة على أساس نوع الجنس ومضيف منفصل لنظام الأفضليات المعمم |
| `MTLRenderPipelineState, Metal shader` | ناقلات/متعهدات أو مكيفات مع نظام الأفضليات المعمم |

## انقل الوظيفة

الموارد المنفصلة، إصدار التصاريح، الظل، التزامن، نقل التطبيقات الأساسية إلى Vector/GlView، وفر خط الأنابيب المعدني الخاص بك كسطح منصة.

### الأجهزة والأسطح والمنسوجات

أنقذوا مالك السطح الأصلي إذا كان المشهد يتطلب أوامر بالميتال، وأعطوا أوامر وأحجام واضحة، وربطوا إطلاق الموارد بالمضيف.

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

كش ملك للخسائر السطحية وتغير الحجم بدون تسرب.

### الأفلام والتوافق البصري

لتشويش، محاولة التأثير المبني، لشقائك الخاص، إصلاح المدخلات وترك الخلفية.

`backdrop_blur.rs`

```rust
use ffcrate::{Align, Color, ImageFit, Node, component, hooks::Scope, view};

#[component]
fn backdrop_blur(cx: &mut Scope<'_>) -> Node {
    let blur = use_state(|| true);
    let toggle = on_press(|e| blur.update(e, |value| !value));
    view! {
        <Stack height={150.0}>
            <Image src="/assets/preview/press.png" fit={ImageFit::Cover}/>
            <Column align={Align::Center} padding={20.0}>
                <Column padding={10.0} radius={8.0} backdrop_blur={if *blur.get() { 12.0 } else { 0.0 }}
                        background={Color::rgba(49, 70, 93, 100)}>
                    <Button key={toggle} action={toggle} label="The background effect"/>
                </Column>
            </Column>
        </Stack>
    }
}
```

**التحقّق من التغييرات**

Compare transparency and scale on a regular and Retina display.

[مرجع المثال](/ar/components/backdrop-blur/)

## تحقّق من النتيجة

إطار مقارن، شكل لون، طلب الإفراج عن الموارد، والتبديل بين سطح الأرض/الخلفية.

## ما يدعمه FFCrate

ولا يوجد محول مشترك للظلال المعدنية أو مستقر كامل لنموذج GPU API لجميع المضيفين.

[توثيق FFCrate](/ar/api/#ffcrate-graphics) · [المصدر الرئيسي](https://developer.apple.com/documentation/metal)
