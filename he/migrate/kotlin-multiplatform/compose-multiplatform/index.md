# Compose Multiplatform - FFCrate

UI-tulkit - ציפוי חלקי

19513 כוכבי GitHub ב 2026-12-04. [מקור אינדיקטור](https://github.com/JetBrains/compose-multiplatform)

## מיפוי ממשקים

| בטיוטה המקורית | FFCrate |
| --- | --- |
| `@Composable, Row, Column, MaterialTheme` | `View, Node, ColorRole` |
| `remember, derivedStateOf, DisposableEffect` | `use_state, use_derived, use_effect` |

## הסבת התכונה

להעביר composables, Modifier, לזכור ולרכב המקומי לתכנית, בנפרד להפעיל זמינות. מהדורות נפוצות מורכבות נשבר על ידי מארחי מטרה.

### המונחים: Modifier and Theme

הזיזו את הגדרות הפריסה ואת סדר של מודטורים המדידה. השתמש בצבעים סמנטיים כמו אסימונים יישומים על כל המארחים.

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

השוואת גדלים ופונט על Android ושולחן העבודה.

[תיעוד הדוגמה](/he/libraries/layout/)

### תופעות לוואי והמדינה

הפוך את מפתחות הסטטוס מפורש.למעשה, לשחרר משאבים כאשר אתה משנה תלות.

`use_effect.rs`

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn editor(cx: &mut Scope<'_>) -> Node {
    let field = use_element_ref();
    use_effect((), move |commands| {
        field.focus(commands);
        None
    });
    view! { <Input reference={field} placeholder="Draft" /> }
}
```

**בדיקת השינויים**

Re Model את הכרטיס, ולאחר מכן מחק אותו ובדוק את הניקיון.

[תיעוד הדוגמה](/he/libraries/hooks/#api)

## בדקו את התוצאה

אילוצים מתקדמים, כיוון הפריסה, אנימציה ומודל מחזור החיים של Android , iOS , ואת האינטרנט.

## במה FFCrate תומך

Compose Runtime, Skiko ו Kotlin Native אינם משולבים באופן אוטומטי לתוך עץ Rust.

[תיעוד FFCrate](/he/libraries/layout/) · [מקור ראשוני](https://www.jetbrains.com/compose-multiplatform/)
