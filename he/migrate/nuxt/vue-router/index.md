# FFCrate

ניתן להעביר ספרייה

4,715 כוכבים GitHub - Vue Router 4 ב 2026-12-04. [מקור אינדיקטור](https://github.com/vuejs/router)

## מיפוי ממשקים

| בטיוטה המקורית | FFCrate |
| --- | --- |
| `createRouter, path, useRoute` | `file_routes!, recognize` |
| `RouterView, beforeEach, KeepAlive` | `LayoutMatch, NavigationStack, guard` |

## הסבת התכונה

המצורף בשם שבילים, kened Outlet ופרמטרים לשולחן התוואי של FFCrate ו-Tol. לאחסן את התסריטים מלפני כל אחד כבדיקה בתוואי היישום.

### כבישים ופרמטרים

שמור את הפרטים של המסלולים, פרמטר סוג ואת המסלולים 404. Named, לארגן את הפונקציות של היווצרות קישורים.

`route_params.rs`

```rust
use ffcrate::{Node, View, file_routes, routing, view};

// index.rs exports PAGE = "orders"; orders/[id].rs exports PAGE = "order".
file_routes!("examples/migration_routes", ROUTES, &'static str);

fn screen(view: &View) -> Node {
    let title = match routing::recognize(ROUTES, &view.route) {
        Some(route) => match route
            .param("id")
            .and_then(|id| id.parse::<u64>().ok())
            .filter(|id| *id > 0)
        {
            Some(id) => format!("Order {id}"),
            None if route.route.page == "orders" => "Orders".to_owned(),
            None => "Order not found".to_owned(),
        },
        None => "Page not found".to_owned(),
    };
    view! { <Heading level={1} text={title} /> }
}
```

**בדיקת השינויים**

השווה צטלבות נתיב סטטיות ודינמיות.

### משמרות וחזרה

תאר איזה דף עובר את המעבר, אשר לבדוק הוא חסום את הכניסה. KeepAlive מביע את נתוני המקרה בערימה.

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

מבטלים את הכניסה של המשמר ובדוק את ההיסטוריה.

[תיעוד הדוגמה](/he/libraries/routing/)

## בדקו את התוצאה

בדוק את נתיב הבסיס, לשנות את הפרמטר עבור אותו מקרה, שמירה והיסטוריה.

## במה FFCrate תומך

הורד רכיבים ו-Vue נשמרים על ידי ניהול זהות מסך בניווטStack.

[תיעוד FFCrate](/he/libraries/routing/) · [מקור ראשוני](https://router.vuejs.org/guide/)
