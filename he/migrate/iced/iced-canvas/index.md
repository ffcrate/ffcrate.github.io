# FFCrate

API וסטנדרטים - כיסוי חלקי

## מיפוי ממשקים

| בטיוטה המקורית | FFCrate |
| --- | --- |
| `canvas::Program, Frame, Geometry` | Vector/Canvas ומדינת הסצנה |
| `Cursor, canvas::Cache, Program::update` | GestureDetector, תמונת מצב ובקשת עדכון מפורשת |

## הסבת התכונה

Disa להרכיב Program::draw /update, Geo cache ו מיפוי אינטראקציה. להעביר את הגיאומטריה ל Vector / Canvas, לקשר את הגבולות לתצוגה ספציפית.

### תוכנית Canvas ושכבות

שבילים חד-פעמיים נפרדים וצבעים. עבור גרפיקה אינטראקטיבית, ממשיכים להשתנות במודל.

`icon.rs`

```rust
use crate::ControlIcon;
use ffcrate::{Align, ColorRole, IconSize, Node, hooks::Scope, view};

fn icon(_cx: &mut Scope<'_>) -> Node {
    view! {
        <Row align={Align::Center} gap={8.0}>
            <Icon glyph={ControlIcon::Checkmark} icon_size={IconSize::L} color_role={ColorRole::Positive}/>
            <Text text="Project ready"/>
        </Row>
    }
}
```

**בדיקת השינויים**

השווה את הקואורדינטות של צמתים בגודל ו- DPI גבוה.

[תיעוד הדוגמה](/he/components/icon/)

### קורייר, כאב ובגידה

הקליר את מערכת הקואורדינט בתוך הבד, להשבית את התבנית כאשר הנתונים משתנים, לא בכל פעם שהקידוד נע ללא פעולה.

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

בדוק את מבחן ה-CDC והתבטל מחוץ ל- Canvas.

[תיעוד הדוגמה](/he/components/gesture-detector/)

## בדקו את התוצאה

בדוק את גרר וגן החיות סביב ⁇ , גודל, נסיגה וניקוי מטמון.

## במה FFCrate תומך

הצנרת שלו דחוסה והצבע האחורי שלה נותרו לא תואמים ל- API.

[תיעוד FFCrate](/he/api/#ffcrate-graphics) · [מקור ראשוני](https://docs.iced.rs/iced/widget/canvas/index.html)
