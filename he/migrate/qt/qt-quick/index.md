# Qt Quick / QML FFCrate

UI-tulkit - ציפוי חלקי

30 כוכבים GitHub - Qt Declarative at 2026-12-04. [מקור אינדיקטור](https://github.com/qt/qtdeclarative)

## מיפוי ממשקים

| בטיוטה המקורית | FFCrate |
| --- | --- |
| `Item, Rectangle, anchors, property` | תצוגה, פרמטרים ותפקידים |
| `State, Transition, NumberAnimation` | המונחים: Pose / Timing |

## הסבת התכונה

תכונות Rewrite, אותות וציר זמן בסצנה ובמעבר.עבור נכס מחייב, לחשב את הערך בתמונה, ה-Qt הקיים compositor לעזוב עבור משטחים מבודדים.

### המונחים, Reference andעיגוןs

להעביר את הממדים והנכסים לקלטי Rust מפורשים. להחליף את התלויים באנקאנקן עם פריסה שבה הגיאומטריה מאושרת על ידי הבדיקה.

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

משנה את רוחב, השוו את החייב לגבול הנכון.

[תיעוד הדוגמה](/he/libraries/layout/)

### מדינות, טרנזיציות והתנהגות

כתוב את מצב הכניסה שלך ואת היציבה, ומה קורה כאשר אתה משנה את המטרה שלך עבור ציר זמן מורכב, לבחור כמה מעברים.

`animation.rs`

```rust
use ffcrate::{Animate, ColorRole, Easing, Node, Transition, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let open = use_state(|| false);
    let toggle = on_press(|e| open.update(e, |value| !value));
    let width = if *open.get() { 210.0 } else { 42.0 };
    let motion = Transition::new(Animate::Width, 260).easing(Easing::EaseInOut);

    view! {
        <Column align={ffcrate::Align::Start} gap={12.0}>
            <Spacer key={31} width={width} height={40.0} radius={8.0}
                    background_role={ColorRole::Accent} transition={motion}/>
            <Button key={toggle} action={toggle} label="Expand / collapse"/>
        </Column>
    }
}
```

**בדיקת השינויים**

באמצע האנימציה, לשנות את המטרה ולהשוות את התוצאה.

[תיעוד הדוגמה](/he/libraries/animation/)

## בדקו את התוצאה

בדוק את מהירות המעבר ואת הפוך, QML הפריסה ממדים, multi-touch, IME להתמקד.

## במה FFCrate תומך

מתורגמן QML ו- QWidget אינם חלק מ- FFCrate.

[תיעוד FFCrate](/he/libraries/animation/) · [מקור ראשוני](https://doc.qt.io/qt-6/qtquick-index.html)
