# JavaFX/OpenJFX FFCrate

UI-tulkit - ציפוי חלקי

3,315 כוכבי GitHub ב 2026-12-04. [מקור אינדיקטור](https://github.com/openjdk/jfx)

## מיפוי ממשקים

| בטיוטה המקורית | FFCrate |
| --- | --- |
| `FXMLLoader, @FXML, ObservableValue` | `View, Node, Scope` |
| `Platform.runLater, Task, Service` | עבודה, פעולה וקידמה |

## הסבת התכונה

להפוך את בקר FXML לסצנות, תכונות / הפניות לערכים ואירועים, ObservableList לתוך שורות מפתח. בחר JavaFX CSS ומעברי סצינה.

### FXML, מחייב ושליטה

לחלץ את המדינה מהבקר FXML.נכסים מנדרינים ותכנים של ילדים מועברים לתפקוד המסך.

`composition.rs`

```rust
use ffcrate::{Node, view};

fn order_row(title: &str, urgent: bool) -> Node {
    view! {
        <Row class="items-center gap-2">
            <Text text={title}/>
            {if urgent { <Text text="Urgent"/> }}
        </Row>
    }
}
```

**בדיקת השינויים**

לבדוק את המצב ללא אלמנט ילדים והגרסה המושלמת.

### UI Flow ו-Asynchronous Task

החישוב הוא מחוץ לב.ההתקדמות והתוצאה מוחלים על המעבד UI, הביטול שייך למקרה של המבצע.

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

לבדוק את הכניסה במהלך ניתוח חמור והחלון נסגר.

[תיעוד הדוגמה](/he/libraries/hooks/#api)

## בדקו את התוצאה

בדוק את בעל המיקוד המקורי, חישוב גודל, שלב מודולל, וערכת סדר האירוע.

## במה FFCrate תומך

גרפן ה-FX ו-JavaFX אינו נכלל ב- FFCrate.

[תיעוד FFCrate](/he/libraries/core/) · [מקור ראשוני](https://openjfx.io/openjfx-docs/)
