# wgpu ⁇ FFCrate

المكتبة: تحتاج إلى مكيّف

18,702 GitHub stars at 2026-12-04. [مصدر المؤشر](https://github.com/gfx-rs/wgpu)

## مطابقة واجهات API

| في المشروع الأصلي | In the FFCrate |
| --- | --- |
| `Adapter, Surface, Device, Queue` | معزولة من طراز GPU |
| `RenderPass, shaders, textures` | ناقل/كانفاس، إيمج، خلفي للسكان الأصليين |

## انقل الوظيفة

فصل الواجهة من الصدر، حدود الأجهزة، الفريق العامل المعني بالسل، الألوان، تحرّكوا مجرّد كانفاس، مُعدّل مُعقّد من نوع GPU يُترك سطحكم الخاص في طلب الاستلام.

### جهاز التدفئة والتدفئة والسطح

حفظ السيطرة على GPU في مضيفها، المشهد يرسل الأوامر والبيانات، والنموذج لا يخزن السطح.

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

Play resize, tool lost, and swapchain format change.

### المنسوجات والآثار البسيطة

قم بحساب ما يمكنك التعبير عنه بالرسوم البيانية المبنيّة، ودع الشاندر مع خط الأنابيب التعسفي إلى الوحدة المتخصصة.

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

Compare alpha, color profile and frame time.

[مرجع المثال](/ar/components/backdrop-blur/)

## تحقّق من النتيجة

التحقق من فقدان السياق، وإعادة بناء السطح، وفحص الأشعة المقطعية، والألفا، والرسوم البيانية المتعلقة بالنموذج العالمي لتحديد المواقع.

## ما يدعمه FFCrate

ولم تدرج في الوثيقة FFCrate أي من الوصلة البينية للفريق العامل المعني بنقل الأسلحة أو الشبكة العالمية لسواتل الملاحة.

[توثيق FFCrate](/ar/api/#ffcrate-graphics) · [المصدر الرئيسي](https://wgpu.rs/)
