# FFCrate

ארכיון תגיות: Partial Cover

494 כוכבי GitHub ב 2026-12-04. [מקור אינדיקטור](https://github.com/emilk/egui_plot)

## מיפוי ממשקים

| בטיוטה המקורית | FFCrate |
| --- | --- |
| `PlotPoints, Line, Legend` | ffcrate-charts וסדרה מוכנה |
| `PlotUi, PlotBounds, allow_zoom` | GestureDetector, Graphic Parameters, Tooltip |

## הסבת התכונה

תרגם סדרה, תצוגה, ו-Zoom לתוך ffcrate-charts . Put ⁇ /hover ואגדות לאירועים, ממפה את מערכת הקואורדינט.

### סדרה, גרזן וחתימות

דילול את מזהה הסדרה היציבה ואת הגדרות האקסקל הנוכחיות. להעביר את המספרים לגרף לאחר חישוב וסינון מודל התחום.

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

לעומת סדר נקודה, טווח והתנהגויות של פירוק נתונים.

### Pan, Zoom and Tooltip

הגדר את הכללים בקנה מידה / translate וגל תאימות.תבנית חתימה קשורה בקנה מידה ומקומי.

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

בדוק את הגלגל / הרדג, איפוס וטווח ריק.

[תיעוד הדוגמה](/he/components/gesture-detector/)

## בדקו את התוצאה

בדוק ערכים בגבולות טווח, דיוק מהיר, הגדלת, איפוס, NN וסדרה ארוכה.

## במה FFCrate תומך

סוגים גרפיים וביצועי GPU צריכים להיות בהשוואה לתרחיש המדויק של המשתמש.

[תיעוד FFCrate](/he/api/#ffcrate-charts) · [מקור ראשוני](https://docs.rs/egui_plot/latest/egui_plot/)
