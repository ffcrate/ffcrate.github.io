# FFCrate

הספרייה צריכה מתאם

22403 GitHub כוכבים 2026-12-04. [מקור אינדיקטור](https://github.com/vueuse/vueuse)

## מיפוי ממשקים

| בטיוטה המקורית | FFCrate |
| --- | --- |
| `useWindowSize, useElementSize, useMediaQuery` | use_dimensions , use_viewport , אמצעי אירוח |
| `useEventListener, useStorage, useDebounceFn` | use_effect , Store, Application Timer |

## הסבת התכונה

מחולקים למנויים מארחים, compute, ויכולות בלבד לדפדפן.עבור כל שימוש ב-Ut Listener/useStorage/useaQuery, שאל את הבעלים, היישום ו-Fallback.

### חלון, תצוגה ומדידות

עבור פתרונות סביבת עבודה, השתמש בגדלי חלונות, עבור תכונות מדיה בדפדפן, לספק מתאם נפרד.

`use_dimensions.rs`

```rust
#[cfg(all(feature = "dimensions", feature = "orientation"))]
fn window_size(cx: &mut ffcrate::hooks::Scope<'_>) -> ffcrate::Node {
    let width = cx
        .use_dimensions()
        .map_or(0.0, |size| size.content().width());
    let status = if width >= 700.0 { "Wide" } else { "Compact" };
    ffcrate::view! { <Text text={status} /> }
}
```

**בדיקת השינויים**

לבדוק את ספירת הגדלה ללא גודל שלילי ביניים.

[תיעוד הדוגמה](/he/libraries/hooks/#api)

### מדיה, אירועים וניקוי

הזיזו את ה- composables שלכם לחיים שלהם.אירועים שיא באמצעות ניקוי; debounce כאשר לא היה חשוב.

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

סוגר את המסך לפני שהזמן מופעל ובדוק ללא השפעה.

[תיעוד הדוגמה](/he/libraries/hooks/#api)

## בדקו את התוצאה

בדוק מנוי כניסה מחדש, ניקוי, SSR ללא אובייקטים של חלונות, ומכשירים לא ידועים.

## במה FFCrate תומך

השימושים של VueUse מתאימים באופן אישי למודול מערכת, או קוד קנייני.

[תיעוד FFCrate](/he/libraries/hooks/) · [מקור ראשוני](https://vueuse.org/guide/)
