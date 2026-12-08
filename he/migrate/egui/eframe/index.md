# FFCrate

הספרייה צריכה מתאם

## מיפוי ממשקים

| בטיוטה המקורית | FFCrate |
| --- | --- |
| `run_native, NativeOptions, eframe::App` | שולחן עבודה: יישום וחלון |
| `Storage, App::save` | תמונה וחנות |

## הסבת התכונה

קח את המסגרת: App::update בסצינה ואת מבנה התחום, יצירתקונטקסט לנקודת האיסוף המארחת.הזיז את הגדרות החלון ואת מפתחות ההתמדה בנפרד.

### שיגור, חלון ולוחמת אירועים

להעביר את הפלטפורמה config ואת תכונות החלון המארחת של מערכת ההפעלה.הפונקציות שהמסגרת האלקטרונית שזרקו בעדכון מועברות לסצנות.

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

פתוח ומשחזר את החלון לאחר הרוח.

[תיעוד הדוגמה](/he/libraries/desktop/)

### המונחים: eframe state

לאסוף רק הגדרות מותאמות אישית, להכין את גרסת הייצוא. ליצור משאבים מקומיים כאשר אתה פותח.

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

Open Save the old version and Recovery.

## בדקו את התוצאה

בדוק את הביקוש, אתחול בהתחלה, חיסכון המדינה וכמה חלונות.

## במה FFCrate תומך

מצבי Glow ו-wgpu eframe אינם מתחברים כגיבוי של FFCrate.

[תיעוד FFCrate](/he/libraries/desktop/) · [מקור ראשוני](https://docs.rs/eframe/latest/eframe/)
