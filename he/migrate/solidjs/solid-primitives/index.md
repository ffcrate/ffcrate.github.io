# FFCrate

הספרייה צריכה מתאם

1,580 כוכבי GitHub ב-2026-12-04. [מקור אינדיקטור](https://github.com/solidjs-community/solid-primitives)

## מיפוי ממשקים

| בטיוטה המקורית | FFCrate |
| --- | --- |
| `createResizeObserver, createElementSize` | `use_dimensions, use_viewport` |
| `makeEventListener, makePersisted, createRoot` | use_effect, נקיה וחנות |

## הסבת התכונה

לזהות את הדפדפנים פרימיטיביים המשמשים.מנויים ומטפלים ברשת להתחבר לבעלים של הסצנה, מחשוב נקי לעבור למנמו.

### פרימיטיביות של מדידה והתחדשות

עבור פריסת החלון, השתמש במדידת סביבת העבודה. עיין בממדים האלמנטים הפריסה המתאימה של המארח.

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

משנה את גודל החלון פעמיים ולבדוק את מצב הקומפקטי.

[תיעוד הדוגמה](/he/libraries/hooks/#api)

### אחסון, אירועים והיקף

בחר את פרימיטיבי מחזור החיים שאתה רוצה, והזיז את המנוי יחד עם הניקוי.תרשם הגדרות מתמשך בפעולה נפרדת.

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

להסיר את הרכיב וחוזר על האירוע החיצוני.

[תיעוד הדוגמה](/he/libraries/hooks/#api)

## בדקו את התוצאה

בדוק את הניקיון כאשר עוזב את המסלול, re- ⁇ והתנהגויות ב SSR.

## במה FFCrate תומך

מקורות הקשורים ל- APIs של הדפדפן, לבדוק על ידי מארח ולהעביר בנפרד.

[תיעוד FFCrate](/he/libraries/hooks/) · [מקור ראשוני](https://primitives.solidjs.community/)
