# Qt Graphs - FFCrate

ארכיון תגיות: Partial Cover

## מיפוי ממשקים

| בטיוטה המקורית | FFCrate |
| --- | --- |
| `GraphsView, LineSeries, ValueAxis` | ffcrate-charts וסדרה מוכנה |
| `GraphsView gestures, Q3D scatter` | GestureDetector, 2D תרשים או GPU מתאם |

## הסבת התכונה

סדרה המצורפת, גרזן, חתימות ובחירת משתמשים לסוגי ffcrate-chart. Remove the dot aggregation מן עץ הרכיב.

### סדרה, אקסס ואגדות

להעביר את התעודות של הסדרה, חתימות וטווחים מהגרף למודל. הכינו את הנקודות לפני שתקראו לו.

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

**בדיקת השינויים**

השווה את הטווח עם הנקודה השלילית והסדרה הריקת.

### אפשרויות, ספינים ורמזים

שמור על בחירת ו pan /zoom כפעולות נפרדות. שמור את תצוגת 3D מאחורי עריכת מיוחד.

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

בדוק את מבחן ה-Fight וביטול התנועה על הקצה.

[תיעוד הדוגמה](/he/components/gesture-detector/)

## בדקו את התוצאה

השוואת טווחים, פערי נתונים, ביצועים מרחפים ואורך סדרות.

## במה FFCrate תומך

עבור גרפים תלת-ממדיים וצללים Qt מיוחדים, לספק את פני השטח שלך.

[תיעוד FFCrate](/he/api/#ffcrate-charts) · [מקור ראשוני](https://doc.qt.io/qt-6/qtgraphs-index.html)
