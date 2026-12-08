# FFCrate

ארכיון תגיות: Partial Cover

12,051,432 npm) הורדה של נתב לשעבר עבור 2026-11 - 2026-1202. [מקור אינדיקטור](https://api.npmjs.org/downloads/point/2026-11-26:2026-12-02/expo-router)

## מיפוי ממשקים

| בטיוטה המקורית | FFCrate |
| --- | --- |
| `app, _layout.tsx, [id].tsx` | `file_routes!, LayoutMatch, recognize` |
| `router.push, router.replace, Tabs` | דגם הניווט והטאקום |
| `Stack.Protected, Link, initialRouteName` | קישורים ואימות נתיב |

## הסבת התכונה

יישום התאמה /s, הנקרא פריסה, פלחי דינמי, ערימות ודרכים מאובטחות.עבור כתובות חיצוניות באמצעות הקישור העמוק הרשום, ופרמטרים דרך API .

### קבצים, הגדרות ופריסות

שמור את המגזרים הציבוריים ואת הפריסה. קבוצות כביש, דף ברירת מחדל והתאמה מזהה סוג באופן מפורש.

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

כתובת URL ישירה פותחת את התוכן והפגז הרצוי.

### כרטיסיות, כרטיסיות וחזרות

בחר מתי ליצור שיא חדש ומתי להחליף את העליון.כל הכרטיסיה יש את מצב הערימה שלה.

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

בעת החלפתו, בדוק את היעדר העמוד הקודם.

[תיעוד הדוגמה](/he/libraries/routing/)

### מסלולים מוגנים ו dipllinks

בדוק את הסוג והתוכן של כתובת ה-URL החיצונית. שמור את כתובת ה-URL של מסך ההמתנה עד שתחתום, ואת אישור API בשרת.

`host_command.rs`

```rust
enum Command {
    OpenOrder(u64),
    Cancel,
}

fn decode(name: &str, payload: &str) -> Option<Command> {
    match name {
        "open-order" => Some(Command::OpenOrder(payload.parse().ok()?)),
        "cancel" if payload.is_empty() => Some(Command::Cancel),
        _ => None,
    }
}
```

**בדיקת השינויים**

חזור על ההתחלה הקרה וחוזר מהדפדפן הסגור.

## בדקו את התוצאה

בדוק קישור קדימה, מסלולים בתוך הכרטיסיה, פתח אישור פתוח, ו-SSR עבור כתובת אתר אינטרנט ציבורית.

## במה FFCrate תומך

ישנם מסלולים פרימיטיביים. NativeTabs, שומרים, וכמה עיצובים הפריסה להשתנות על ידי API.

[תיעוד FFCrate](/he/libraries/routing/) · [מקור ראשוני](https://docs.expo.dev/router/introduction/)
