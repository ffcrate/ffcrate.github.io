# React Native Skia ⁇ FFCrate

المكتبة؛ التغطية الجزئية

8،799 نجوم جيت هوب في 2026-12-04. [مصدر المؤشر](https://github.com/wcandillon/react-native-skia)

## مطابقة واجهات API

| في المشروع الأصلي | In the FFCrate |
| --- | --- |
| `Canvas, Path, Group, Image` | `Vector/Canvas, Node::image` |
| `RuntimeEffect, Skia shader, backdrop` | أوامر رندس، عودروببلر، مكيف GPU |

## انقل الوظيفة

(د) أن تُحوّل (كانفاس) إلى (باث)، صور، نُصّ، مقطع، تركيبة، تُحوّل الهندسة البسيطة إلى (فيكتور/كانفاس)، مُراقبين في محطة (ffcrate-graphics) وخلفية محددة.

### القياسات الأرضية والنص والغطاسات

قم بتفكيك الصورة في الهندسة البسيطة والصور والنص

`icon.rs`

```rust
use crate::ControlIcon;
use ffcrate::{Align, ColorRole, IconSize, Node, hooks::Scope, view};

fn icon(_cx: &mut Scope<'_>) -> Node {
    view! {
        <Row align={Align::Center} gap={8.0}>
            <Icon glyph={ControlIcon::Checkmark} icon_size={IconSize::L} color_role={ColorRole::Positive}/>
            <Text text="Project ready"/>
        </Row>
    }
}
```

**التحقّق من التغييرات**

Compare the image with another DPI and the font scale.

[مرجع المثال](/ar/components/icon/)

### القصاصات والمرشحات والمظلات

وبالنسبة للضبابية القائمة، تحقق من الحدود وتكلفة إعادة رسم الحدود، وتتحول الوحدة في وقت متأخر إلى الطرف المدعوم أو تترك وراء مكيف وحدة المشتريات العالمية.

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

Take a scroll shot and comparison the limits of the effect.

[مرجع المثال](/ar/components/backdrop-blur/)

## تحقّق من النتيجة

تحقق من النقاط المرجعية في مختلف إدارة شؤون الإعلام، وملامح الألوان، وحجم النص، وميزانية الإطار.

## ما يدعمه FFCrate

سكيا كاملة APIلا تقدم آثار الـ (سي في جي) و مشاهير الـ (سي ف جي)

[توثيق FFCrate](/ar/api/#ffcrate-graphics) · [المصدر الرئيسي](https://github.com/Shopify/react-native-skia)
