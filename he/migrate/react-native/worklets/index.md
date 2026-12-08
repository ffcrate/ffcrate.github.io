# תגובות על FFCrate

ארכיון תגיות: Partial Cover

14,081,926 npm) החזרת מכוניות עבור 2026-11-26 - 2026-1202. [מקור אינדיקטור](https://api.npmjs.org/downloads/point/2026-11-26:2026-12-02/react-native-worklets)

## מיפוי ממשקים

| בטיוטה המקורית | FFCrate |
| --- | --- |
| `createWorkletRuntime, scheduleOnRuntime` | תוכנית רשומה ועבודה |
| `scheduleOnRN, runtime lifecycle` | על פעולות_worklet וזיהוי |

## הסבת התכונה

לשכתב את גוף העבודה לתפקוד דטרמיניסטי עם נתונים בבעלות זרם.עבור את המסרים שהועתקו ולהגדיר בנפרד את ביטול, הסגר ואירוע הסיום.

### תכונות, עובד ושכר

לשכתב את החישוב כפונקציה על הערכים המועברים.התאמת התוכנית מוגדרת ברישום המארח.

`worklets.rs`

```rust
use ffcrate::{ActionKind, Node, component, hooks::Scope, view};

// Register the worker implementation under this ID in the host.
const PROGRAM: u64 = 39_202;

#[component]
fn calculate(cx: &mut Scope<'_>) -> Node {
    let status = use_state(|| "Idle".to_owned());
    let worker = use_worklet(PROGRAM);
    let run = on_press(|event| {
        status.set(event, "Running".to_owned());
        worker.spawn(event);
        worker.run(event, "48");
    });
    let cancel = on_press(|event| worker.cancel(event));
    cx.on_worklet(&worker, |event| match event.action.kind {
        ActionKind::WorkletProgress
        | ActionKind::WorkletSucceeded
        | ActionKind::WorkletFailed => status.set(event, event.action.value.clone()),
        ActionKind::WorkletCancelled => status.set(event, "Cancelled".to_owned()),
        _ => {}
    });
    view! {
        <View class="gap-2">
            <Text text={status.get()} />
            <Row class="gap-2">
                <Button action={run} label="Calculate" />
                <Button action={cancel} label="Cancel" />
            </Row>
        </View>
    }
}
```

**בדיקת השינויים**

Run משתי עותקים ובדוק כי האירועים תואמים את המפתח הרצוי.

[תיעוד הדוגמה](/he/libraries/hooks/#api)

### פיצוי, התקדמות וביטול

התקדמות תהליכים / צואה / מזוקק / מצופה.לאחר המסך סגור, לדחות את תגובות מזהה ההשקה מאוחר.

`query_result.rs`

```rust
#[derive(Default)]
struct Query<T> {
    active: u64,
    result: Option<Result<T, String>>,
}

impl<T> Query<T> {
    fn start(&mut self) -> u64 {
        self.active += 1;
        self.active
    }

    fn finish(&mut self, ticket: u64, result: Result<T, String>) -> bool {
        if self.active != ticket {
            return false;
        }
        self.result = Some(result);
        true
    }
}
```

**בדיקת השינויים**

יוצר ריצה שנייה ומספק את התוצאה הראשונה אחרונה.

## בדקו את התוצאה

לבטל את המשימה הארוכה, לסגור את המסך לפני התשובה, ולבדוק כי המשחק הבא משתמש מזהה חדש.

## במה FFCrate תומך

הזרם להגדיר וערכים משותפים תלויים בקוד המארח.JS וחפצים שנלכדים אינם מיובאים.

[תיעוד FFCrate](/he/libraries/worklets/) · [מקור ראשוני](https://docs.swmansion.com/react-native-worklets/)
