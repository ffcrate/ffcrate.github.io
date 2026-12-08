# FFCrate

שמרו הודעות ולוגיקת עדכון, החליפו את עץ הפקדים וחברו משימות ומינויים למארח.

## מיפוי ממשקים

| בטיוטה המקורית | FFCrate |
| --- | --- |
| `application, view, update, Message` | `Scene::view, Scene::update, Action` |
| `Task::perform, Subscription` | עבודה, אפקט ניקוי, חנות |
| `Row, Column, Length::Fill, Theme` | תצוגה, Flex, Basis, Roles of Colors |
| `text_input::Id, scrollable::Id` | פקודות יסוד ועונש |

## הסבת התכונה

להעביר מסך אחד לאותה נתוני קלט.

### אלם ראי/עדכון ומסר

Both reducers receive a typed message and modify the supplied counter.

```rust
enum Message { Add, Reset }

fn update(count: &mut u32, message: Message) {
    match message {
        Message::Add => *count = count.saturating_add(1),
        Message::Reset => *count = 0,
    }
}
```

`counter_reducer.rs`

```rust
enum Message {
    Add,
    Reset,
}

fn update(count: &mut u32, message: Message) {
    *count = match message {
        Message::Add => count.saturating_add(1),
        Message::Reset => 0,
    };
}
```

**בדיקת השינויים**

Dispatch Add twice and Reset. Both reducers produce 1, 2 and 0.

### משימות ומנוי

משימה חד פעמית ומנוי ארוך טווח נושאים חוזים שונים.אירועים מגיעים למודל באמצעות זיהוי ובדיקות רלוונטיות.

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

מבטלים את החישוב, השוו את ההתקדמות והפעלה מחדש.

[תיעוד הדוגמה](/he/libraries/hooks/#api)

### Widgets, אורך והגדרות תצוגה

חישוב כלל להקצאת המרחב בכל ציר, להעביר את הנושא לתפקידים סמנטיים וגרסאות ניתנות לבדיקה.

`layout.rs`

```rust
use ffcrate::{ColorRole, Node, Track, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let wide = use_state(|| true);
    let toggle = on_press(|e| wide.update(e, |value| !value));
    let columns = if *wide.get() {
        vec![Track::Pixels(108.0), Track::Fr(1.0)]
    } else {
        vec![Track::Fr(1.0)]
    };

    view! {
        <Column gap={12.0}>
            <Grid columns={columns} gap={8.0}>

                <Text text="Project Atlas" padding={9.0} radius={6.0} background_role={ColorRole::Control}/>
                <Text text="Design" padding={9.0} radius={6.0} background_role={ColorRole::Control}/>
                <Text text="Project Nova" padding={9.0} radius={6.0} background_role={ColorRole::Control}/>
                <Text text="Research" padding={9.0} radius={6.0} background_role={ColorRole::Control}/>
            </Grid>
            <Button key={toggle} action={toggle} label="Change column count"/>
        </Column>
    }
}
```

**בדיקת השינויים**

השווה טקסט קצר וארוך עם גודל חלון זהה.

[תיעוד הדוגמה](/he/libraries/layout/)

### מיקוד, לגלול ופקודות התוכנית

עבור הגלול, לשמור על ההתחלה נפרדת מן המוקד להתאושש לאחר הבנייה.

`use_element_ref.rs`

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn form(cx: &mut Scope<'_>) -> Node {
    let field = use_element_ref();
    let focus = on_press(|event| {
        field.focus(event.commands);
        field.select_all(event.commands);
    });
    view! {
        <View class="gap-2">
            <Input reference={field} placeholder="Order code" />
            <Button action={focus} label="Select code" />
        </View>
    }
}
```

**בדיקת השינויים**

לבדוק את המעבר המיקוד עם הכפתור ולחזור לעמדה של הרשימה.

[תיעוד הדוגמה](/he/libraries/hooks/#api)

32,200 כוכבי GitHub ב 2026-12-04. [מקור אינדיקטור](https://github.com/iced-rs/iced)

## השוואה ל־FFCrate

### מודל הפעולה

#### `iced`

הודעת קישורי קרח, עדכון וצפייה במחזור יישומים דמוי אלם.

[תיעוד הפרויקט](https://book.iced.rs/)

#### FFCrate

FFCrate גם מאפשר לך לעזוב את העדכון מפורש, ולבנות סימן עצמאי מ Node. אותו מודל ניתן להאכיל לדפדפן SSR ללא אירועים בכתב יתר.

[תיעוד FFCrate](/he/libraries/core/)

### אספקה ודוגמאות

#### `iced`

Iced פועל reusable widgets על שולחן העבודה ואינטרנט עם התקנה מארחת.

[תיעוד הפרויקט](https://book.iced.rs/)

#### FFCrate

FFCrate מספק קטלוג של סיפורים משותפים עבור שולחן עבודה, מארחים ניידים ודפדפנים, כמו גם כלי בנייה משלו עבור Windows ו macOS.

[תיעוד FFCrate](/he/libraries/storybook/)

## תעדו את ההתנהגות המקורית

כתוב הודעה - עדכון, מנוי ו-Tams. בחר מסך עם Canvas ותוצאה סינכרונית שיש לה שאילתות תחרותיות.

## הסבת התצוגה

שמור על עדכון Rust בנפרד ו התקשר אליו מ Scene::update, להעביר את העץ ל- Node. מנויים ו-Tick להתחבר באמצעות אירועים מארחים. Width / אורך להמיר להגבלות תצוגה מפורשות.

## נתונים ומארח

העברת משימות לחבילת העבודה, להשאיר את ביטול וחסינות עם הבעלים. Canvas-primitives העברה לפעולות ולבדוק את התפוקה של ה-GPU.

## השוו בין שתי הגרסאות

בדוק את עקבות המדינה, לסגור את החלון עם מנוי פעיל, את ההתנהגות של לוח המערכת ואת סדר המקלדת.

[תיעוד הפרויקט](https://book.iced.rs/)

## ספריות וכלים

- [wgpu](/he/migrate/iced/wgpu/index.md)
- [דרוויד / Piet](/he/migrate/iced/druid/index.md)
- [מנצח](/he/migrate/iced/winit/index.md)
- [iced_aw](/he/migrate/iced/iced-aw/index.md)
- [קרח Canvas](/he/migrate/iced/iced-canvas/index.md)
