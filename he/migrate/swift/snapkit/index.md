# SnapKit - FFCrate

ארכיון תגיות: Partial Cover

20,345 GitHub כוכבים ב 2026-12-04. [מקור אינדיקטור](https://github.com/SnapKit/SnapKit)

## מיפוי ממשקים

| בטיוטה המקורית | FFCrate |
| --- | --- |
| `makeConstraints, edges, priority` | צפייה ברשת, ⁇ , ממדים |
| `updateConstraints, remakeConstraints` | צילום: View props |

## הסבת התכונה

להמיר את MakeConstraints ועדכוןConstraints לרזולוציה בגודל, זיהוי והקצאת חלל בתצוגה.חסוך פריסות שונות עבור מצב קומפקטי ורחב.

### הגבלות ולינה

ראשית, לבטא את הציר הראשי ואת התרעות, ולשחרר את המגבלות ההדדיות המורכבות של הקבוצה לתוך מיכלים מקוננות.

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

השווה את הגרסאות הצרות והרחבות של המסך.

[תיעוד הדוגמה](/he/libraries/layout/)

### מגבלות דינמיות ושיפוץ

לעבור את הפריסה לחלון המוסכם.אם הגיאומטריה מונפשת, הגדר את זמן המעבר בנפרד.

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

להפוך את המכשיר ולבדוק היכן עובר סף הפריסה החדשה.

[תיעוד הדוגמה](/he/libraries/hooks/#api)

## בדקו את התוצאה

בדוק את הטקסט הגדול, רוחבים שונים, מעבר בין אוריינטציות וגבולות מקלדת.

## במה FFCrate תומך

עבור הגבלות שרירותיות בין סניפי עץ, חישובים ממדיים מפורשים או מתאם ייצוגי Native יידרשו.

[תיעוד FFCrate](/he/libraries/layout/) · [מקור ראשוני](https://snapkit.github.io/SnapKit/)
