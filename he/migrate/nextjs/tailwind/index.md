# FFCrate

המונחים: Partialציפו

99,118 כוכבי GitHub ב-2026-12-04. [מקור אינדיקטור](https://github.com/tailwindlabs/tailwindcss)

## מיפוי ממשקים

| בטיוטה המקורית | FFCrate |
| --- | --- |
| `flex, grid, gap, p-*` | צפייה ושיעורים! |
| `dark:, hover:, sm:, arbitrary values` | תפקיד הצבעים, מדינת UI, מדדי חלונות |

## הסבת התכונה

הזיזו את הצבעים ואת המרווחים לשיעורים סמנטיים. Replace flex/grid ו-Rash/focus עם FFCrate שימושיות.

### שימושים ופריסה

Rewrite תומך בכלים כדי להתאים שיעורי FFCrate. ערכים ספציפיים CSS מיוצגים על ידי שדות תצוגה.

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

לבדוק כיוון, פער, עטיפה וגודל בגודל בינוני במיכל צר.

[תיעוד הדוגמה](/he/libraries/layout/)

### נושאים ומאפיינים

להעביר את המשמעות של הנושא כתפקיד.Breakpoint compute מן המדידה, ובחירתי האטה מטה מהמדינה של המרכיב המסוים.

`theme.rs`

```rust
use ffcrate::{ColorRole, Node, Theme, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let dark = use_state(|| false);
    let toggle = on_press(|e| dark.update(e, |value| !value));
    let theme = if *dark.get() {
        Theme::Dark
    } else {
        Theme::Light
    };

    view! {
        <Column theme={theme} padding={15.0} gap={9.0} radius={10.0}
                background_role={ColorRole::Surface}>
            <Text text="Project ready" color_role={ColorRole::Positive}/>
            <Button key={toggle} action={toggle} label="Switch panel theme"/>
        </Column>
    }
}
```

**בדיקת השינויים**

משנה את הנושא וחוזר על הבדיקה על מסך צר ורחב.

[תיעוד הדוגמה](/he/libraries/theme/)

## בדקו את התוצאה

השווה את הסדר של overdefinitions, העברות שורות, גדלים ב-320 ו-1440 px, RTL וניגודיות גבוהה.

## במה FFCrate תומך

המסגרת אינה שוללת את Tailwind config ו- CSS שרירותי על בד Native.

[תיעוד FFCrate](/he/guides/styling/) · [מקור ראשוני](https://tailwindcss.com/docs/styling-with-utility-classes)
