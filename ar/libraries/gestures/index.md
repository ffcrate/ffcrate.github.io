# الإيماءات

تعرّف على النقر والسحب وإيماءات اللمس المتعدّد. اجمع أدوات التعرّف وعالج المراحل التي يحتاجها المشهد.

المنصات - macOS · Windows :: الشبكة العالمية.

تتعامل أدوات التعرّف مع النقر والضغط المطوّل والسحب والمسح والقرص والدوران. اضبط عتبات التفعيل والمراحل التي ترسل إجراءات.

اسمح لأدوات التعرّف بالعمل معًا أو التنافس على الإدخال. لبناء إيماءة مخصّصة، اجمع أحداث المؤشر أو عالج مراحل السحب.

## البدء السريع

macOS أو Windows · من جذور المستودع

```sh
cargo run --locked --offline -p ffcrate-gallery
```

تحقق من الإيماءات على منطقة المؤشر والقيود الأفقية للحركة.

## JSX

```rust
use ffcrate::{ActionKind, ColorRole, Gesture, GestureConfig, Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let distance = use_state(|| 0_i32);
    let drag = on(ActionKind::PanMove, |e| {
        distance.set(e, e.action.delta.x.round() as i32)
    });
    let config = GestureConfig {
        pan_distance: 12.0,
        ..GestureConfig::default()
    };
    let label = format!("Horizontal offset: {} px", distance.get());

    view! {
        <GestureDetector key={drag} action={drag} gestures={Gesture::PAN} gesture_config={config}
                         height={98.0} padding={14.0} radius={10.0}
                         background_role={ColorRole::AccentSoft}>
            <Text wrap={true} text={label}/>
        </GestureDetector>
    }
}
```

## Usage

```rust
use ffcrate::{ActionKind, Gesture, GestureConfig, Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let distance = use_state(|| 0_i32);
    let drag = on(ActionKind::PanMove, |e| {
        distance.set(e, e.action.delta.x.round() as i32)
    });
    let config = GestureConfig {
        pan_distance: 12.0,
        ..GestureConfig::default()
    };
    let label = format!("Horizontal offset: {} px", distance.get());

    view! {
        <GestureDetector key={drag} action={drag} gestures={Gesture::PAN} gesture_config={config}
                         class="p-3 bg-accent-soft rounded-lg" height={80.0}>
            <Text text={label}/>
        </GestureDetector>
    }
}
```

## Rust API

### التعرف على

- [`Gesture`](/api/rust/ffcrate/struct.Gesture.html) - Press, pan, binch, turn, fast swipe and hover.
- [`GestureDetector`](/api/rust/ffcrate/struct.GestureDetector.html) - Recognises gestures from pointer events.
- [`GestureConfig`](/api/rust/ffcrate/struct.GestureConfig.html) Limits on activation, speed, direction and number of pointers.
- [`GestureComposition`](/api/rust/ffcrate/enum.GestureComposition.html) Simultaneous or competitive recognition.

### مراحل وأحداث

- [`GestureEvent`](/api/rust/ffcrate/struct.GestureEvent.html) Moving, speed, scale, angle and phase.
- [`Node::on_gesture`](/api/rust/ffcrate/struct.Node.html#method.on_gesture) Separate action for the selected gesture and phase.
- [`Node::on_pointer`](/api/rust/ffcrate/struct.Node.html#method.on_pointer) - الاشتراك في التدفق الخام للمنصب.

## القيود

- للتحقق من الرسوم المتحركة، استخدم جهاز الاستشعار.عندما تتعرض نزاعات البان والركض، حدد حدود المحور.
