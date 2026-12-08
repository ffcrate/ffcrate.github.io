# FFCrate

API וסטנדרטים - כיסוי חלקי

## מיפוי ממשקים

| בטיוטה המקורית | FFCrate |
| --- | --- |
| `GoToAsync, Routing.RegisterRoute, QueryProperty` | כתובת: DTO |
| `ShellItem, ShellSection, PopAsync` | ניווט לאזור |

## הסבת התכונה

UR URIs, היררכיה של המסלול, זבובים, וכרטיסיות עם מפתחות FFCrate.הזיז מסלול אחד למארח קיים, לשמור על שאר הקבוצות בערימה נפרדת.

### כבישים ושאילתה

לשחזר את כתובת ה-URL המדויקת ואת תיק הפרמטר המוסכם עם בדיקת סוג.Do לא להעביר אובייקטים Shell ל- Rust ABI.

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

לבדוק את הכניסה הישירה עם פרמטר תקף ולא חוקי.

### ספאם, ערימות וחזרות

ניתוק ערימות של כרטיסיות לפי המדינה, לקבוע את פקודות החזרה לכל עומק ודיאלוג זמני.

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

משנה את הכרטיסיה וחוזרים למצב הקודם.

[תיעוד הדוגמה](/he/libraries/routing/)

## בדקו את התוצאה

בדוק את ערימה אחורית, קישור מופרך, שחזור הכרטיסיות וצו המנוי.

## במה FFCrate תומך

FFCrate אינו יוצר Native .NET MAUI Shell. ליישם את תבנית הפאנל ב Node.

[תיעוד FFCrate](/he/libraries/routing/) · [מקור ראשוני](https://learn.microsoft.com/en-us/dotnet/maui/fundamentals/shell/)
