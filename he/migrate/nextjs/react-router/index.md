# FFCrate

ניתן להעביר ספרייה

56,660 כוכבי GitHub 2026-12-04. [מקור אינדיקטור](https://github.com/remix-run/react-router)

## מיפוי ממשקים

| בטיוטה המקורית | FFCrate |
| --- | --- |
| `createBrowserRouter, useParams, path params` | `file_routes!, recognize, Match::param` |
| `Outlet, index route, useOutletContext` | `_layout.rs, LayoutMatch, Context` |
| `loader, action, redirect, errorElement` | הסכם כביש, תוצאה, Suspense |
| `Link, useNavigate, replace, back` | ניווט, היסטוריה של מערכת |

## הסבת התכונה

שמרו את הכתובת, פרמטרי הנתיב ופרמטרי השאילתה בטבלת הנתיבים. טענו נתונים בשירות ושמרו את מצב הטעינה לכל מסך בסצנה.

### כביש, פרדוקסים ולא נמצאו

הגדר את הנתיב / הזמנות /:id / מן ההוראות / [id]rs קובץ לבדוק להמיר את הפרמטר לפני הורדה. בנקודת קצה הדפדפן, להשאיר את קוד התגובה 404 עבור דפים לא ידועים.

```tsx
import { createBrowserRouter, useParams } from "react-router";

function Order() {
  const { id } = useParams();
  return <h1>Order {id}</h1>;
}

export const router = createBrowserRouter([
  { path: "/", element: <h1>Orders</h1> },
  { path: "/orders/:id", element: <Order /> },
  { path: "*", element: <h1>Page not found</h1> },
]);
```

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

Open /orders/1042/, / הזמנות / לא-איד / דרך אקראית.

### הפריסה והמצב

שים את הכותרת המשותפת ואת ההקשר בפריסת הענף. צור את ענף האינדקס בנפרד.ההקשר לסצנת הילד צריך להיות מסופק בעת שליחתו.

`context.rs`

```rust
use ffcrate::{
    Node, component,
    hooks::{Context, Scope},
    view,
};

static WORKSPACE: Context<&'static str> = Context::new("example.workspace", || "Unassigned");

#[component]
fn badge(cx: &mut Scope<'_>) -> Node {
    let workspace = use_context(&WORKSPACE);
    view! { <Text text={*workspace} /> }
}

#[component]
fn page(cx: &mut Scope<'_>) -> Node {
    let personal = use_state(|| false);
    let switch = on_press(|event| personal.update(event, |value| !value));
    let workspace = if *personal.get() { "Personal" } else { "Team" };
    let badge = cx.provide_context(&WORKSPACE, workspace, |cx| cx.child("badge", badge));
    view! {
        <View class="gap-2">
            {badge}
            <Button action={switch} label="Switch workspace" />
        </View>
    }
}
```

**בדיקת השינויים**

Go בין דפי הילד ובדוק את הטיוטה הכללית.

[תיעוד הדוגמה](/he/libraries/hooks/#api)

### טעינה, פעולה וההפניה

הזיזו את ההורדה ל-Widget מוכן ושולחים את הפעולה בנפרד. HTTP הפנה המדינה חזרה ממארחת האינטרנט.

`suspense.rs`

```rust
use ffcrate::{Node, Resource, component, view};

#[component]
fn order(resource: &Resource<Result<String, String>>) -> Node {
    view! {
        <Suspense fallback={<Text>Loading order...</Text>}>
            {order_result(resource.read()?.as_ref())}
        </Suspense>
    }
}

fn order_result(result: &Result<String, String>) -> Node {
    result.as_ref().map_or_else(
        |error| view! { <Text class="text-danger">{error}</Text> },
        |title| view! { <Heading level={1}>{title}</Heading> },
    )
}
```

**בדיקת השינויים**

לבדוק את השגיאה להורדה, הגשת מוצלח ושינוי כתובת האתר לאחר 303.

### קישור, מעברים וחזרות

בחר להחליף את הרשומה או להוסיף לערימה.האינטרנט דורש כתובת ודפדפן בחזרה, וה Native דורש מפתח עותק.

`navigation_stack.rs`

```rust
use ffcrate::{NavigationStack, Node, component, hooks::Scope, view};

#[component]
fn navigation_stack(cx: &mut Scope<'_>) -> Node {
    let window = cx.window();
    let root = knob(cx, "navigation-stack", "start").to_owned();
    let stack_name = format!("storybook-nav:{root}");
    let next = on_press(|e| {
        NavigationStack::load(e.model, window, &stack_name, &root).push(e.model, "details");
    });
    let previous = on_press(|e| {
        NavigationStack::load(e.model, window, &stack_name, &root).pop(e.model);
    });
    let stack = NavigationStack::load(cx.model(), window, &stack_name, &root);
    stack.render(|screen| {
        if stack.can_pop() {
            view! {
                <Column gap={10.0}>
                    <Text text="Project Atlas"/>
                    <Button key={previous} action={previous} label="Back to"/>
                </Column>
            }
        } else {
            view! {
                <Column gap={10.0}>
                    <Text text={screen.route()}/>
                    <Input key={screen.key(1)} placeholder="Black before the passage"/>
                    <Button key={next} action={next} label="Opening details"/>
                </Column>
            }
        }
    })
}
```

**בדיקת השינויים**

לאחר ההחלפה, אין מסך ביניים בסיפור.

[תיעוד הדוגמה](/he/components/navigation-stack/)

## בדקו את התוצאה

פתחו את הכתובת המקוננת ישירות. בדקו הפניה, חזרה וחיבור הדף לקוד לאחר טעינה מחדש.

## במה FFCrate תומך

נתיבי קבצים ו־NavigationStack מטפלים בהתאמת נתיבים ובמצב לכל ביקור. העבירו את ה־loaders וה־actions של React Router לשכבת הנתונים והשרת.

[תיעוד FFCrate](/he/libraries/routing/) · [מקור ראשוני](https://reactrouter.com/start/modes)
