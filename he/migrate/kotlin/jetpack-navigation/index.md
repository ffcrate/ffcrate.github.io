# אנדרואידX ניווט FFCrate

ארכיון תגיות: Partial Cover

## מיפוי ממשקים

| בטיוטה המקורית | FFCrate |
| --- | --- |
| `NavHost, composable(), navArgument` | קובץ_ Paths!, מסלול ו- Type Check |
| `popBackStack, SavedStateHandle` | דגם הניווט וההפצה |

## הסבת התכונה

Rewrite גרף יעדים, טיעונים, עזרה המדינה ומערכת חזרה למסלולים וניווטStack. Save App Link filters ו המזהים עבור התחלה קרה.

### NavGraph וטיעוני נתיב

לחלק את התצורה של הגרף לתוך מסלולי קבצים, פריסה וקריאה מפורשת של הפרמטר.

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

לבדוק את ההגדרה וה- 404.

### SavedstateHandle ו-Android Back

להעביר את מצב ההקלטה למפתח המקרה שלו.חסוך את כפתור החומרה ועיבוד המערכת בנפרד.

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

בדוק את המסך המשוחזר לאחר ההפעלה מחדש.

[תיעוד הדוגמה](/he/libraries/routing/)

## בדקו את התוצאה

הפעל מחדש, קשר עמוק למסך הקן ולמערכת חזרה עם מקלדת פתוחה.

## במה FFCrate תומך

חיזוי חזרה וסידורים אוטומטיים של שמירת המדינהHandle דורש אימות והתאמה.

[תיעוד FFCrate](/he/libraries/routing/) · [מקור ראשוני](https://developer.android.com/guide/navigation)
