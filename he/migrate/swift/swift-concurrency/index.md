# FFCrate

API וסטנדרטים צריכים מתאם

## מיפוי ממשקים

| בטיוטה המקורית | FFCrate |
| --- | --- |
| `Task, TaskGroup, @MainActor` | צוות ויצירה |
| `AsyncStream, withTaskCancellationHandler` | חנות ותפעול דור |

## הסבת התכונה

התאמת השחקן בידוד וביטול מובנה עם בעלי המשימה Rust. Pass היו תמונות בבעלות UI ממטמת חלקים קדימה באמצעות אירועים מארחים.

### משימות, MainActor וביטול

בנפרד את החישוב ואת היישום של התוצאה. במשימה, להעביר את הנתונים הרצויים בבעלות, לקרוא את התוצאות באזור UI.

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

מבטל את הקבוצה כאשר אתה יוצא ופותח עותק חדש.

[תיעוד הדוגמה](/he/libraries/hooks/#api)

### AsyncSequence and Late Results

לארגן את זרימת התמונות ואת שלטון הסיום, להפוך את ביטול התחבורה בנפרד מן המסנן של אירועים מאוחר.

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

לאחר ביטול, התגובה אינה משנה את מצב המסך השני.

## בדקו את התוצאה

בדוק ביטול כאשר סוגרים את ההורה, בקשות מקבילות וללא עדכוני רקע לסצנת ההשמדה.

## במה FFCrate תומך

שחקנים ו- TaskGroup Swift אינם מבוצעים ב-Rust .הסימנטים של כל משימה מוגדרים על ידי הגבול.

[תיעוד FFCrate](/he/libraries/worklets/) · [מקור ראשוני](https://docs.swift.org/swift-book/documentation/the-swift-programming-language/concurrency/)
