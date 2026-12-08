# מחוות

זהו הקשות, גרירות ומחוות מרובות מגע. שלבו מזהי מחוות וטפלו בשלבים שהסצנה צריכה.

macOS: Windows

המזהים מטפלים בהקשות, לחיצות ארוכות, גרירות, החלקות, צביטות וסיבוב. הגדירו ספי הפעלה ובחרו אילו שלבים שולחים פעולות.

אפשרו למזהים לעבוד יחד או להתחרות על הקלט. למחווה מותאמת, שלבו אירועי סמן או השתמשו בשלבי גרירה.

## התחלה מהירה

macOS או Windows · מן השורש של המאגר

```sh
cargo run --locked --offline -p ffcrate-gallery
```

בדוק את התנהגויות על אזור המדד והגבלות תנועה אורגניות.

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

## שימוש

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

### זיהוי

- [`Gesture`](/api/rust/ffcrate/struct.Gesture.html) - Press, pan, צובט, Turn, שטף מהיר ורחף.
- [`GestureDetector`](/api/rust/ffcrate/struct.GestureDetector.html) - הכרה בתנועות מאירועים מצביעים.
- [`GestureConfig`](/api/rust/ffcrate/struct.GestureConfig.html) Limits על הפעלה, מהירות, כיוון ומספר נקודות.
- [`GestureComposition`](/api/rust/ffcrate/enum.GestureComposition.html) Simultaneous או תחרותי הכרה.

### שלבים ואירועים

- [`GestureEvent`](/api/rust/ffcrate/struct.GestureEvent.html) נע, מהירות, גודל, זווית ושלב.
- [`Node::on_gesture`](/api/rust/ffcrate/struct.Node.html#method.on_gesture) פעולה נפרדת למחווה ולשלב שנבחר.
- [`Node::on_pointer`](/api/rust/ffcrate/struct.Node.html#method.on_pointer) - מנוי לזרימת הגלם של המצביע.

## הגבלות

- כדי לבדוק את האנימציה, השתמש במכשיר החיישן.כאשר פנ ו ספינות סכסוכים, הגדר את גבולות המזרן.
