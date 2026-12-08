# Dioxus Router FFCrate

ארכיון תגיות: Partial Cover

## מיפוי ממשקים

| בטיוטה המקורית | FFCrate |
| --- | --- |
| `Routable, Route, Layout` | קובץ_ Paths!, לזהות ולסוג פרמטר |
| `Link, use_navigator, navigation history` | `Link, NavigationStack, deep links` |

## הסבת התכונה

התאמת רוסל enum, Outlet ו use_navigator עם קבצי נתיב, טיעונים מטיפוס וניווטStack.

### סוגים, enum ו-Knedways

שמור את צורת ה-URL ומיפוי המסלול, אל תסמכו על תאימות מאקרו.הזיזו פריסות מקוננות על פני סניפים.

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

בדוק 404, %-encoded פרמטרים ו-Kncast.

### קישור וניווט

השוואת ערימה / Window scoping, הדפדפן בחזרה וכתובת בר. תן לכל אחד מהם את המפתח שלו.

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

דוחק, להחליף, לשחזר את השיא הקודם.

[תיעוד הדוגמה](/he/libraries/routing/)

## בדקו את התוצאה

בדוק את הפריסה קינון, בחזרה, קישור עמוק והצלת הגדרות.

## במה FFCrate תומך

Dioxus routing עץ ומאקרו אינם תואמים ישירות עם FFCrate.

[תיעוד FFCrate](/he/libraries/routing/) · [מקור ראשוני](https://dioxuslabs.com/learn/0.7/essentials/router/)
