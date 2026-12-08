# Tauri Shell / Sidecars FFCrate

הספרייה צריכה מתאם

828,634 npm) @tauri-apps/plugin-shell הורדות עבור 2026-11 - 2026-1202. [מקור אינדיקטור](https://api.npmjs.org/downloads/point/2026-11-26:2026-12-02/@tauri-apps/plugin-shell)

## מיפוי ממשקים

| בטיוטה המקורית | FFCrate |
| --- | --- |
| `Command.create, shell permissions` | אימות מאפשר ותשלום |
| `Child, stdout events, kill` | עובדים ועצרו |

## הסבת התכונה

פקודות Invent ו-Lifecycle Sidecar. בחר חוברות עבור משימות יישום, להשאיר תהליך נפרד עם המארח עם פרוטוקול לאפשרות המיועד.

### הוראות ופרמטרים הניתנים לעריכה

מותר לבצע פעולות כדי לקבל סוגים וטיעונים מפורשים. Leave the Execucar to the Native Application Fiter.

`host_command.rs`

```rust
enum Command {
    OpenOrder(u64),
    Cancel,
}

fn decode(name: &str, payload: &str) -> Option<Command> {
    match name {
        "open-order" => Some(Command::OpenOrder(payload.parse().ok()?)),
        "cancel" if payload.is_empty() => Some(Command::Cancel),
        _ => None,
    }
}
```

**בדיקת השינויים**

שלח שיטה לא מוכרת וערך של הסוג הלא נכון.

### זרימה של זרימה, ביטול וכל החיים

לקשר את התהליך למבצע ולבעלים, להגביל בנפרד את גודל התפוקה ואת שיטת ההשלמה כאשר אתה סוגר את החלון.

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

סגרו את החלון במהלך תהליך פעיל ובדקו ללא עדכון מאוחר.

[תיעוד הדוגמה](/he/libraries/hooks/#api)

## בדקו את התוצאה

בדוק את הסגר, זמן, כוכב מחדש, ודחייה של טענות בלתי צפויות.

## במה FFCrate תומך

אין הוראות API ומשלוח צד תואם את Tauri ב FFCrate.

[תיעוד FFCrate](/he/libraries/worklets/) · [מקור ראשוני](https://v2.tauri.app/plugin/shell/)
