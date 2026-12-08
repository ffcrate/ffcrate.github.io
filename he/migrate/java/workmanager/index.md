# FFCrate

ארכיון תגיות: Partial Cover

## מיפוי ממשקים

| בטיוטה המקורית | FFCrate |
| --- | --- |
| `Worker, WorkRequest, Constraints` | מתכנן אורח ועבודת צוות עבור התהליך |
| `enqueueUniqueWork, ExistingWorkPolicy, retry` | מזהה בר-קיימא, מחסומים וחזרה |

## הסבת התכונה

הדגשת אחד-off/periodic, הייחודיות והמגבלות.קישור עובד למשימות של מערכת ההפעלה, מורידה את ffcrate-transfer, חוזרת ללא תופעות לוואי של מזהה משימה קבוע.

### יישום ותכנון

השאירו את ההוצאה לפועל עם מגבלות מערכת ההפעלה על הפלטפורמה הנתמכת, העבירו את המשימות של התהליך הפעיל לתכנית בוטלה במפורש.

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

השוו את ההתנהגות כאשר הרשת מנותקת והתהליך נפסק.

[תיעוד הדוגמה](/he/libraries/hooks/#api)

### משימות ייחודיות וחזרות

כתוב את מדיניות KEEP/REPLACE ואת מצב הביניים.עבור I/O, שמור את מזהה הפעולה כאשר חזר על עצמו.

`versioned_import.rs`

```rust
use std::collections::BTreeMap;

#[derive(Default, Debug, PartialEq, Eq)]
struct Preferences {
    compact: bool,
    limit: u32,
}

fn read_export(fields: &BTreeMap<String, String>) -> Result<Preferences, &'static str> {
    if fields.get("version").map(String::as_str) != Some("1") {
        return Err("unsupported export version");
    }
    Ok(Preferences {
        compact: fields
            .get("compact")
            .ok_or("missing compact")?
            .parse()
            .map_err(|_| "invalid compact flag")?,
        limit: fields
            .get("limit")
            .ok_or("missing limit")?
            .parse()
            .map_err(|_| "invalid page limit")?,
    })
}
```

**בדיקת השינויים**

Restart לאחר עיבוד חלקי ובדיקת idempotence.

## בדקו את התוצאה

בדוק את הרשת, מגבלות סוללות, הפעלה מאוחרת והחלמה לאחר מותו של התהליך.

## במה FFCrate תומך

שרשרת ו-observable WorkInfo זקוקים לבעלים ולאחסון.

[תיעוד FFCrate](/he/libraries/worklets/) · [מקור ראשוני](https://developer.android.com/develop/background-work/background-tasks/persistent)
