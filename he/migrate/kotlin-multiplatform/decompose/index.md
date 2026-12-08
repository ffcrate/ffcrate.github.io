# המונחים: FFCrate

ארכיון תגיות: Partial Cover

2,887 כוכבי GitHub ב 2026-12-04. [מקור אינדיקטור](https://github.com/arkivanov/Decompose)

## מיפוי ממשקים

| בטיוטה המקורית | FFCrate |
| --- | --- |
| `ChildStack, ComponentContext` | `NavigationStack + Scope` |
| `StateKeeper, InstanceKeeper, backHandler` | מודל הצילום והמעבר הציבורי |

## הסבת התכונה

התאמת ערימות הילד, למשל שומר, ומשמר המדינה להעביר את מזהה הילד לניווטStack וכותבים נתוני שחזור סדרתיים.

### מטרות וקשרי ילדים

הקונפדרציה של אובייקט הילד מתרגמת לתצוגה ופרמטרים, וזהות למפתח הדוגמא.

`routing.rs`

```rust
use ffcrate::{NavigationStack, Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let window = cx.window();
    let open = on_press(|e| {
        NavigationStack::load(e.model, window, "orders", "/orders/").push(e.model, "/orders/42/");
    });
    let back = on_press(|e| {
        NavigationStack::load(e.model, window, "orders", "/orders/").pop(e.model);
    });
    let stack = NavigationStack::load(cx.model(), window, "orders", "/orders/");
    let detail = stack.can_pop();
    let page = stack.current();
    let (action, caption) = if detail {
        (back, "Back to")
    } else {
        (open, "Open Project Atlas")
    };

    stack.render(|screen| {
        let input = if detail {
            view! { <Spacer/> }
        } else {
            view! { <Input key={screen.key(1)} placeholder="List draft"/> }
        };
        view! {
            <Column gap={8.0}>
                <Text text={page.route()}/>{input}
                <Button key={action} action={action} label={caption}/>
            </Column>
        }
    })
}
```

**בדיקת השינויים**

פתח את אותה המטרה פעמיים ומשווה את המצב.

[תיעוד הדוגמה](/he/libraries/routing/)

### התאוששות ומעבר הפוך

לכתוב את השדות והגרסה הסידוריים.Recover and Build Runtime מטפל בנפרד.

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

מציינים את מותו של התהליך ואת פתיחתו של ילד פעיל בעבר.

## בדקו את התוצאה

בדוק את ערימה המוות של התהליך, לשמור על טיוטה של ילד לא פעיל, ולבטל משימות ילדים מרחוק.

## במה FFCrate תומך

אתה צריך מודל התמדה משלך ומתאים מחזור חיים.ספרייה Decompose לא לרוץ על FFCrate.

[תיעוד FFCrate](/he/libraries/routing/) · [מקור ראשוני](https://arkivanov.github.io/Decompose/)
