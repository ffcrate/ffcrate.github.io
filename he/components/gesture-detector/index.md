# GestureDetector

דווחו לסצנה על שלבי הקשה, גרירה, צביטה או מחווה מוגדרת אחרת.

פלטפורמות - macOS , Windows והאינטרנט.

[Storybook Controls](/playground/components/gesture-detector/) · [דוגמה:](/playground/embed/components/gesture-detector/)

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

## דוגמה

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

## שיטות

- `Node::gestures` (`Gesture`) - מסכת מחווה לזיהוי עבור Node::detector.
- `gesture_config` (`GestureConfig`) - תנאי הפעלה והרכב.
- `on_gesture` (`(Gesture, GesturePhase, u64)`) - פעולה של מחווה מסוימת ושלב.
- `on_pointer` (`u64`) - פעולה לאירועים לא מעובדים.

### זיהוי

Select קבוצה של התנהגויות עבור פני השטח.בדוגמה, אתה יכול ללחוץ, לדחוף, לסדר שני אינדיקטורים ו- Long-touch.הסצנה מקבלת אירוע עם קואורדינטים, ולקבלת התנהגויות מתאימות, מהירות או סולם.

### פורדס וג'יסטרים קומפוזיטיים

`GestureConfig` קובע את המרחק, הדחייה, טווח המזרקה המותר וסדר של גלאי התחרות.רשום את השלבים הנדרשים דרך `on_gesture`.העברת `on_pointer`, כאשר גלאי נדרש על השלבים היבשים של המדד.

[Rust API](/api/rust/ffcrate/struct.GestureDetector.html)
