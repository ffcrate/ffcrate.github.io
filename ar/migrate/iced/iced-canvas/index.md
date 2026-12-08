# "كانفاس" الجليدية FFCrate

مؤشرات الأداء والمعايير؛ التغطية الجزئية

## مطابقة واجهات API

| في المشروع الأصلي | In the FFCrate |
| --- | --- |
| `canvas::Program, Frame, Geometry` | Vector/Canvas and the state of the scene |
| `Cursor, canvas::Cache, Program::update` | GestureDetector ولقطة الحالة وطلب التحديث صراحةً |

## انقل الوظيفة

Disassemble Program::draw /update, geometry cache and interaction mapping. Transfer the geometry to Vector/Canvas, link the boundaries to a specific viewport.

### برنامج وطبقات الغلاف الجوي

مسارات و طلاءات غير قابلة للنقاش، بالنسبة للرسوم البيانية التفاعلية، استمر في التحول إلى النموذج.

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

Compare the coordinates of nodes at resize and high DPI.

[مرجع المثال](/ar/components/icon/)

### حامل الحقيبة والمخبأ والبطلان

توضيح نظام التنسيق داخل الكتانوس، وإبطال النمط عندما تتغير البيانات، ليس في كل مرة يتحرك فيها الشعار بدون عمل.

`gesture_detector.rs`

```rust
use ffcrate::{ActionKind, ColorRole, Gesture, Node, component, hooks::Scope, view};

#[component]
fn gesture_detector(cx: &mut Scope<'_>) -> Node {
    let distance = use_state(|| 0_i32);
    let drag = on(ActionKind::PanMove, |e| {
        distance.set(e, e.action.delta.x.round() as i32)
    });
    view! {
        <GestureDetector key={drag} action={drag} gestures={Gesture::PAN} height={98.0}
                         padding={15.0} background_role={ColorRole::AccentSoft} radius={9.0}>
            <Text text={format!("Drag horizontally: {} px", distance.get())}/>
        </GestureDetector>
    }
}
```

**التحقّق من التغييرات**

تحقق من اختبار ضرب وإلغاء خارج كانفاس.

[مرجع المثال](/ar/components/gesture-detector/)

## تحقّق من النتيجة

تحقق من سحب و زووم حول الضمادات و إعادة سحب و إزالة الصلصة

## ما يدعمه FFCrate

ولا يزال خط الأنابيب الذي وضعته ونسخة الطلاء المدعمة به غير متوافقين مع مؤشرات الأداء التطبيقية.

[توثيق FFCrate](/ar/api/#ffcrate-graphics) · [المصدر الرئيسي](https://docs.iced.rs/iced/widget/canvas/index.html)
