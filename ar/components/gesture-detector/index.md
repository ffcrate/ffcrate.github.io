# GestureDetector

أرسل إلى المشهد مراحل النقر أو السحب أو القرص أو أي إيماءة مهيّأة.

منابر - macOS, Windows and the web.

[Storybook Controls](/playground/components/gesture-detector/) · [مثال على البناء](/playground/embed/components/gesture-detector/)

## JSX

```rust
use ffcrate::{ActionKind, Gesture, Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let offset = use_state(|| 0_f32);
    let drag = on(ActionKind::PanMove, |e| offset.set(e, e.action.delta.x));
    view! { <GestureDetector key={drag} action={drag} gestures={Gesture::PAN} class="p-4 bg-accent-soft">
        <Text text={format!("Shift: {:.0}", offset.get())}/>
    </GestureDetector> }
}
```

## مثال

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

## الطرائق

- `Node::gestures` (`Gesture`) - قناع لفتة معترف بها لـ Node::detector.
- `gesture_config` (`GestureConfig`- ظروف التنشيط وتكوينه.
- `on_gesture` (`(Gesture, GesturePhase, u64)`) - عمل لفتة ومرحلة معينة.
- `on_pointer` (`u64`- العمل من أجل أحداث غير مجهزة.

### التعرف

Select مجموعة من الإيماءات للسطح.في المثال، يمكنك النقر، الضغط، مقياس اثنين من المؤشرات واللمس الطويل.المشهد يتلقى حدث مع إحداثيات، و، للحصول على الإيماءات المناسبة، السرعة أو المقياس.

### الأصوات والخطوات المركبة

`GestureConfig` يحدد المسافة، والتأخير، ومساحة المحور المسموح بها، ونظام الكشف المتنافس. تسجيل المراحل اللازمة من خلال `on_gesture` نقل `on_pointer`، عندما يكون هناك حاجة إلى الكشف عن المراحل الخام للمؤشر.

[Rust API](/api/rust/ffcrate/struct.GestureDetector.html)
