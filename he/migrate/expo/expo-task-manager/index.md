# Exput Taskmanager / רקע - FFCrate

ארכיון תגיות: Partial Cover

3,134,578 npm) הורדות לשעבר של Expo-task-manager עבור 2026-11-26 - 2026-1202. [מקור אינדיקטור](https://api.npmjs.org/downloads/point/2026-11-26:2026-12-02/expo-task-manager)

## מיפוי ממשקים

| בטיוטה המקורית | FFCrate |
| --- | --- |
| `TaskManager.defineTask, BackgroundTask` | עבודה ורישום מארח |
| `task payload, unregisterTaskAsync` | יומן עסקה |

## הסבת התכונה

הגדר את סוגי המשימות והלוגו בתחילת התהליך. השתמש ב- OS לעבודה תקופתית, להורדה בהשעיה - OS Handoff ffcrate-transfer, עבור משימות תהליכים - אבני עבודה.

### רישום וביצוע

חישוב בתוך התהליך להירשם תחת תעודת זהות. תקופתיות של מערכת ההפעלה על פי כללים מוגבלים, לשמור אותו עבור מתאם הפלטפורמה.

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

Distinguish בין הפסקת תהליכים, סגירת מסך והפסקת יישום.

[תיעוד הדוגמה](/he/libraries/hooks/#api)

### הגנה על נתונים ושיקום

כתוב את הגירסה, מזהה ומחסום המשימה לפני המעבר ל-OS. בעת הפעלה מחדש, לשחזר רק את הרשומות הנוכחיות.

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

Restart במהלך המבצע ולוודא שאין הקלטה כפולה.

## בדקו את התוצאה

בדוק את Reboot, ביטול, reboot או הפעלה מחדש, רקע מתחיל ו debugging על מכשיר אמיתי.

## במה FFCrate תומך

ההחלטה להשיק מתבצעת על ידי מערכת ההפעלה.אין ערובה אוניברסלית של מרווח או פעולה לאחר סיום כפוי.

[תיעוד FFCrate](/he/libraries/worklets/) · [מקור ראשוני](https://docs.expo.dev/versions/latest/sdk/background-task/)
