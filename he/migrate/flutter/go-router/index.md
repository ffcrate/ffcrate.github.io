# FFCrate

ארכיון תגיות: Partial Cover

## מיפוי ממשקים

| בטיוטה המקורית | FFCrate |
| --- | --- |
| `GoRoute, goNamed, pathParameters` | `file_routes!, Match::param` |
| `ShellRoute, StatefulShellRoute, redirect` | LayoutMatch, ערימה על הכרטיסיה, שומר |

## הסבת התכונה

התאמת GoRoute/ShellRoute/redirect, שביל ושאילתה עם קבצי נתיב הניתנים על ידי UI ושער Auth. לבדוק שתי ערמות עצמאיות עבור tab-shell.

### נתיב ופרמטרים

שמור את כתובת ה-URL ונקרא מעברים כתפקודי בניין כתובת.נקה את ההגדרה והבדוק לפני הבקשה.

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

השווה כניסה ישירה ואישת הזמנה לא נכונה.

### Shell, הפניה ושימור

תאר איזו ערימה נשמרת עבור כל ענף פגזים, החל את חוק האישור לפני הקישור הישיר.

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

Switch כרטיסיות, בדוק הפניות לאחור ובחזרה.

[תיעוד הדוגמה](/he/libraries/routing/)

## בדקו את התוצאה

השוואת כתובת URL ישירה, חזרה, לשמור ערימה של הכרטיסייה וניתוק קשר עמוק לאחר הכניסה.

## במה FFCrate תומך

יש לבטא את השגחת הפגזים והשיקום שלהם במפורש.

[תיעוד FFCrate](/he/libraries/routing/) · [מקור ראשוני](https://pub.dev/packages/go_router)
