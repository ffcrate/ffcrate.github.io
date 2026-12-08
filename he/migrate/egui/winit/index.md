# FFCrate

הספרייה צריכה מתאם

6,317 GitHub כוכבים 2026-12-04. [מקור אינדיקטור](https://github.com/rust-windowing/winit)

## מיפוי ממשקים

| בטיוטה המקורית | FFCrate |
| --- | --- |
| `ApplicationHandler, WindowAttributes` | אפשרויות ל- WindowSpec, Teams |
| `WindowEvent, ScaleFactorChanged, RedrawRequested` | אירועים, ViewportSnapshot, בקשת עדכון |

## הסבת התכונה

לרשום את אירועי Windowevent, לולאה אירועים וסוגי חלון המערכת.תרגם תצוגה, נקודה, מפתחות מחזור חיים ליישום / צ'סטין. עבור מארח נוסף, אתה יכול ליישם את Canvas ולהעביר אירועים.

### לולאה אירועים ותכונות חלון

הגדר בעל יחיד של מחזור ותרגם חלונות על ידי שם וצורה.אם הניצחון נשמר, להטביע את הסצנה מעבר לגבול המארח.

`desktop.rs`

```rust
use ffcrate::{GlobalId, Node, WindowSpec, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let presented = use_state(|| false);
    let toggle = on_press(|e| presented.update(e, |value| !value));
    let spec = WindowSpec::new("Project inspector", "inspector", 520, 370).custom_chrome(true);

    let window = if *presented.get() {
        view! {
            <Dialog id={GlobalId::new(36)} title={spec.title} on_dismiss={toggle}>
                <Text text={format!("{} × {} · /{}", spec.width, spec.height, spec.route)}/>
            </Dialog>
        }
    } else {
        view! { <Spacer/> }
    };
    view! {
        <Column gap={9.0}>
            <Text text="Secondary window route: inspector" wrap={true}/>
            <Button key={toggle} action={toggle} label="Show window"/>
            {window}
        </Column>
    }
}
```

**בדיקת השינויים**

צור שני חלונות וסגור אחד ללא סיום השני.

[תיעוד הדוגמה](/he/libraries/desktop/)

### אירועים, מדדי משקל והתמקדות

קישור לגודל, DPI וכיוון לצילום יחיד.Return בקשה לאחר שינוי המודל או הגיאומטריה המארחת.

`use_viewport.rs`

```rust
#[cfg(all(feature = "dimensions", feature = "orientation"))]
fn geometry_status(cx: &mut ffcrate::hooks::Scope<'_>) -> ffcrate::Node {
    let status = match cx.use_viewport() {
        Some(snapshot) => format!(
            "{} px · {:?} · revision {}",
            snapshot.dimensions.content().width(),
            snapshot.orientation.screen,
            snapshot.revision
        ),
        None => "Waiting for window measurement".to_owned(),
    };
    ffcrate::view! { <Text text={status} /> }
}
```

**בדיקת השינויים**

הזיזו את החלון למסך אחר ובדקו את הטקסט וערכו בדיקות.

[תיעוד הדוגמה](/he/libraries/hooks/#api)

## בדקו את התוצאה

בדוק מקרוב/suspend/resume, DPI, לוח מודעות, קלט IME ו- ⁇ על כל מערכת ההפעלה.

## במה FFCrate תומך

מארחים FFCrate יש מאטריקס צר יותר של פלטפורמות.

[תיעוד FFCrate](/he/libraries/desktop/) · [מקור ראשוני](https://docs.rs/winit/latest/winit/)
