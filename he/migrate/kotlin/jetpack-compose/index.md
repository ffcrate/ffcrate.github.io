# Jetpack Compose - FFCrate

UI-tulkit - ציפוי חלקי

## מיפוי ממשקים

| בטיוטה המקורית | FFCrate |
| --- | --- |
| `@Composable, Modifier, LazyColumn` | Node, View and Content Features |
| `remember, LaunchedEffect, DisposableEffect` | `Scope, use_state, use_effect` |

## הסבת התכונה

העברת composables, Modifier הפריסה / Input semantics, וזכור את זה ניתן ל Node, GestureDetector, s, ו-Switch הציל במפורש.בדוק את הדירה, LazyColumn, וקן גלילה עצים בנפרד.

### הצלחות ו-Tices

להעביר את הקלטים כערכים Rust ולקבל את הילד עבור רכיב החריץ; לשמור את מזהה הרשימה מהמודל.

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

השווה את החלפת שני קווים שונים.

### חשיפה, זיכרון ואפקטים

חריצים הם שמות של קובצים.אפקטים הם העבודה החיצונית של ביצוע, שימושיות נדרשים כדי reregister.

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

בדוק את היצירה מחדש עם מפתח חדש ואת מחזור החיים של ההשפעה.

[תיעוד הדוגמה](/he/libraries/hooks/#api)

## בדקו את התוצאה

בדוק את TalkBack, RTL ו Android חזרה משלוח לאחר recomposition ו-Turn.

## במה FFCrate תומך

AndroidView ו-Build-in Surfaces צריכים מתאם מקורי. Compose Runtime אינו פועל.

[תיעוד FFCrate](/he/libraries/layout/) · [מקור ראשוני](https://developer.android.com/compose)
