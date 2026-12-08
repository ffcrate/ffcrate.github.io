# Egui_plot ⁇ FFCrate

المكتبة؛ التغطية الجزئية

494 نجوم جيت هوب في 2026-12-04 [مصدر المؤشر](https://github.com/emilk/egui_plot)

## مطابقة واجهات API

| في المشروع الأصلي | In the FFCrate |
| --- | --- |
| `PlotPoints, Line, Legend` | ffcrate-charts and prepared series |
| `PlotUi, PlotBounds, allow_zoom` | محررة، بارامترات خطية، توتيب |

## انقل الوظيفة

سلسلة تحويلات، مشهد، وزووم إلى ffcrate-charts.

### السلسلة والفؤر والتوقيعات

تحيّي الهويّات المستقرّة للسلسلة، والإطارات المحورية الحالية، وحوّل الأرقام إلى الرسم البياني بعد حساب وتصفية نموذج النطاق.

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

Compare point order, range, and data break behavior.

### Pan, zoom and tooltip

وضع القواعد المتعلقة بالحجم/الترجمة والتوافق التام - يرتبط شكل التوقيع بالحجم والمستوى المحلي.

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

تحقق من العجلة/الدراجة، إعادة التشكيل، النطاق الفارغ.

[مرجع المثال](/ar/components/gesture-detector/)

## تحقّق من النتيجة

تحقق من القيم عند حدود النطاق، الدقة السريعة، التكبير، إعادة التشغيل، النا إن، السلسلة الطويلة.

## ما يدعمه FFCrate

وينبغي مقارنة الأنواع الخماسية وأداء وحدة التوزيع العالمي بالتصور الدقيق للمستعمل.

[توثيق FFCrate](/ar/api/#ffcrate-charts) · [المصدر الرئيسي](https://docs.rs/egui_plot/latest/egui_plot/)
