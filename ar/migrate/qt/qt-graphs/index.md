# FFCrate

المكتبة؛ التغطية الجزئية

## مطابقة واجهات API

| في المشروع الأصلي | In the FFCrate |
| --- | --- |
| `GraphsView, LineSeries, ValueAxis` | ffcrate-charts and prepared series |
| `GraphsView gestures, Q3D scatter` | مُعدّل للأثاث، أو مُعدّل للرسوم البيانية 2 دال أو مُكيّف للوحدة العامة |

## انقل الوظيفة

سلسلة ملحقات، فؤوس، توقيعات، اختيار المستخدم إلى أنواع ffcrate-chart.

### السلسلة، الأكسس والسندات

نقل هويات السلسلة والتوقيعات والمسافات من الرسم البياني إلى النموذج جهز النقاط قبل تسمية الصدر

`typed_state.rs`

```rust
#[derive(Clone, Debug, Default, PartialEq, Eq)]
struct Orders {
    selected: Option<u64>,
}

enum Message {
    Select(u64),
    Leave,
}

fn reduce(state: &mut Orders, message: Message) {
    state.selected = match message {
        Message::Select(id) => Some(id),
        Message::Leave => None,
    };
}
```

**التحقّق من التغييرات**

Compare the range with the negative point and the empty series.

### الإختيارات والدوارات والأدلة

وفروا الاختيار والاختناق كإجراءين منفصلين، وحافظوا على وجهة نظر الـ 3D خلف إصدار متخصص.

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

تحقق من اختبار ضرب وإلغاء الحركة على الحافة.

[مرجع المثال](/ar/components/gesture-detector/)

## تحقّق من النتيجة

Compare ranges, data gaps, hover performance, and series length.

## ما يدعمه FFCrate

من أجل رسمات ثلاثية الأبعاد و مظلات القطة المتخصصة، توفير سطحك الخاص.

[توثيق FFCrate](/ar/api/#ffcrate-charts) · [المصدر الرئيسي](https://doc.qt.io/qt-6/qtgraphs-index.html)
