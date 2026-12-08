# Motion ⁇ FFCrate

المكتبة؛ التغطية الجزئية

36,057 GitHub stars at 2026-12-04. [مصدر المؤشر](https://github.com/motiondivision/motion)

## مطابقة واجهات API

| في المشروع الأصلي | In the FFCrate |
| --- | --- |
| `motion.div, variants, transition` | `Motion, Pose, Timing` |
| `AnimatePresence, layoutId` | الوجود، البطل، مفاتيح الطاولة |
| `drag, MotionValue, useReducedMotion` | `GestureDetector, Motion, ReduceMotion` |

## انقل الوظيفة

لفتات منفصلة، وعمليات انتقالية، وتصميم، ووجود: نقل الممتلكات إلى الحركة/العمل/التصوير، والتصميم المشترك إلى الهرو، والمستوى/المستوى إلى مستوى تقدير دورة الحياة.

### الناجين والمتغيرات والانتقالات

اكتبي موقفك الأولي والنهائي، مُدّة وسهلة، عندما تغيّرين هدفكِ، قسّمي تحرككِ من موقعكِ الحالي.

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

Interrupt the transition in the middle and change the target.

[مرجع المثال](/ar/libraries/animation/)

### العدم والتصميم المشترك

الوصل بدائرة حياة الطبقة والشيء المشترك لهوية مستقرة هدف الاختفاء يتطلب منك أن تبقي عقدة الانتقال

`layers.rs`

```rust
use ffcrate::{ActionKind, Align, ColorRole, GlobalId, Layer, Node, Placement, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let draft = use_state(String::new);
    let floating = use_state(|| false);
    let move_it = on_press(|e| floating.update(e, |value| !value));
    let edit = on(ActionKind::Change, |e| {
        draft.set(e, e.action.value.clone())
    });
    let layer = (*floating.get()).then(|| Layer::anchored(move_it, Placement::Below));

    view! {
        <Column gap={9.0} align={Align::Start}>
            <Button key={move_it} action={move_it} label="Move draft"/>
            <Portal id={GlobalId::new(16)} layer={layer}>
                <Input key={edit} action={edit} width={212.0} text={draft.get().as_str()}
                       placeholder="Write a note" background_role={ColorRole::Field}
                       border_role={ColorRole::Border} radius={6.0}/>
            </Portal>
        </Column>
    }
}
```

**التحقّق من التغييرات**

أغلقت الطبعة وفتحتها فوراً وتحققت من عدم وجود تركيب غير ضروري

[مرجع المثال](/ar/libraries/layers/)

### السحب، قيم الحركة والتقليل من الحركة

في هذه اللفتة، وصف الحدود ومالك التمثال، في المحاكاة والإستقبال والتوقف، والنظر في أفضلية النظام للتنقل.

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

سحب ببطء تشخيصيا، إلغاء وتكرار مع خفض الحركة.

[مرجع المثال](/ar/components/gesture-detector/)

## تحقّق من النتيجة

تحقق من العكس في منتصف الفترة الانتقالية، والانتهاء من تغيير المسار وتخفيض الحركة.

## ما يدعمه FFCrate

ويحتاج المحرك إلى نقل يدوي للتوقيتات والقياسات والرسوم.

[توثيق FFCrate](/ar/libraries/animation/) · [المصدر الرئيسي](https://motion.dev/docs/react-layout-animations)
