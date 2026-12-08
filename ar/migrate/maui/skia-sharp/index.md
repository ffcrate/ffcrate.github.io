# SkiaSharp ⁇ FFCrate

المكتبة: تحتاج إلى مكيّف

5654 نجوم جيت هوب في 2026-12-04 [مصدر المؤشر](https://github.com/mono/SkiaSharp)

## مطابقة واجهات API

| في المشروع الأصلي | In the FFCrate |
| --- | --- |
| `SKCanvas, SKPath, SKPaint` | ناقل، نود، مصممة في الرسوم البيانية |
| `SKSurface, shaders, ClipPath` | Canvas or a separate GPU adapter |

## انقل الوظيفة

Convert SKCanvas primitive commands, lay down resource preparation and pixel benchmarks, put complex effects and GPU shaders behind a separately tested surface.

### SKCanvas, paint and text

افصل المسار الثابت، اللون والنص، احول الهندسة الناقلية في أجزاء، واحتفظ بنظام التنسيق.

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

Compare the exterior of the two DPIs.

[مرجع المثال](/ar/components/icon/)

### السطح والمصفوفات والمقاطع

بالنسبة للمقشرات المعقدة والمرشحات، وصف الحد الأدنى من الاحتمالات، استخدم الضباب المبني في النص الذي يطابقه.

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

تحقق من الشفافية والارتطام على حافة الطبقة

[مرجع المثال](/ar/components/backdrop-blur/)

## تحقّق من النتيجة

تحقق من الضباب/التخفيف، ومقاييس النص، و P3/sRGB، والتصدير والذاكرة.

## ما يدعمه FFCrate

The rasterizer and SkiaSharp effects are not reused in Canvas FFCrate.

[توثيق FFCrate](/ar/api/#ffcrate-graphics) · [المصدر الرئيسي](https://learn.microsoft.com/en-us/dotnet/api/skiasharp)
