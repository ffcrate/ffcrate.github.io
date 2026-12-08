# FFCrate

ארכיון תגיות: Partial Cover

36,057 GitHub כוכבים ב 2026-12-04. [מקור אינדיקטור](https://github.com/motiondivision/motion)

## מיפוי ממשקים

| בטיוטה המקורית | FFCrate |
| --- | --- |
| `motion.div, variants, transition` | `Motion, Pose, Timing` |
| `AnimatePresence, layoutId` | שם הסרטון: Hero, Stable Keys |
| `drag, MotionValue, useReducedMotion` | `GestureDetector, Motion, ReduceMotion` |

## הסבת התכונה

מחוות נפרדות, מעברים, פריסה ונוכחות. העברת נכסים ל Motion / Pose / Timing, הפריסה משותפת להרואין, עלייה / בלתי חשוב לאנימציה מחזור חיים.

### Animate, גרסאות ומעברים

כתוב את התנוחה הראשונית והאחרונה שלך, משך הזמן וההקלות שלך כאשר אתה משנה את המטרה שלך, למדוד את התנועה שלך מהמיקום הנוכחי שלך.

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

**בדיקת השינויים**

Interrupt המעבר באמצע ולשנות את המטרה.

[תיעוד הדוגמה](/he/libraries/animation/)

### אחריות משותפת ופריסת שותפים

טיפול במחזור החיים של השכבה, והאובייקט המשותף לזהות יציבה.אנימציה של היעלמות דורש ממך לשמור על הקשר עבור המעבר.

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

**בדיקת השינויים**

סגור ופותח מיד את השכבה, לבדוק את היעדר ההתקנה מיותרת.

[תיעוד הדוגמה](/he/libraries/layers/)

### דרגו, ערכי תנועה וצמצום התנועה

במחווה, לתאר את הגבולות ואת הבעלים של המגילה, באנימציה, האינטרפולציה והפסקה.חשב את העדפה המערכת לתנועה.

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

**בדיקת השינויים**

לאט לאט למשוך דיאגונלי, לבטל ולחזור עם תנועה מופחתת.

[תיעוד הדוגמה](/he/components/gesture-detector/)

## בדקו את התוצאה

בדוק את הפוך באמצע המעבר, את ההשלמה בשינוי המסלול ותנועה מופחתת.

## במה FFCrate תומך

המנוע זקוק להעברה ידנית של תזמון, מדידות ו- MotionValue.

[תיעוד FFCrate](/he/libraries/animation/) · [מקור ראשוני](https://motion.dev/docs/react-layout-animations)
