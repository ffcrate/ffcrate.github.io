# FFCrate

הספרייה צריכה מתאם

7,065 כוכבי GitHub ב 2026-12-04. [מקור אינדיקטור](https://github.com/junit-team/junit-framework)

## מיפוי ממשקים

| בטיוטה המקורית | FFCrate |
| --- | --- |
| `@Test, @ParameterizedTest, @BeforeEach` | `Cargo test, Rust fixtures` |
| `JUnit extensions, UI assertions` | ערכת מבחן עבור הבמה, ריצה נפרדת של מארח |

## הסבת התכונה

הזיזו את טבלאות הפרמטר ואת התקנון ל- Rust, השאירו את בדיקות החוזה של שני המימושים בקצה ה- API הישן.

### תיקונים, טענות ופרמטריזציה

העברת קלטות וציפיות, לתקן את המדינה בתחילת כל מבחן. Rust מקרים אוספים טבלה של ערכים או בדיקות פרטניות.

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

השווה את הכיסוי של מעבר מוצלח וסטייה.

### אינטגרציה וגבול המערכת

שמור בדיקות שירות Java ליד השרת.עבור FFCrate, לבדוק את ה- Node Semantics ואירוע, ולאחר מכן לאשר את מערכת ההפעלה.

`button.rs`

```rust
use ffcrate::{Align, ButtonVariant, Node, component, hooks::Scope, view};

#[component]
fn button(cx: &mut Scope<'_>) -> Node {
    let saved = use_state(|| false);
    let save = on_press(|e| saved.set(e, true));
    let label = if *saved.get() {
        "preserved"
    } else {
        "Keeping the report"
    };
    view! {
        <Column align={Align::Center}>
            <Button key={save} action={save} label={label}
                    variant={ButtonVariant::Primary} enabled={!*saved.get()}/>
        </Column>
    }
}
```

**בדיקת השינויים**

עושה אחד עם מיקוד אמיתי ואחד ללא חלון פלטפורמה.

[תיעוד הדוגמה](/he/components/button/)

## בדקו את התוצאה

הפעל קבוצה ישנה/חדשה עם אותו נתונים, לבדוק את הקרע ואת בידוד המדינה הכללי.

## במה FFCrate תומך

JVM בדיקות הרחבות וגישה ל-JDK משמשים רק במודולים קודמים.

[תיעוד FFCrate](/he/api/#ffcrate-testkit) · [מקור ראשוני](https://docs.junit.org/current/user-guide/)
