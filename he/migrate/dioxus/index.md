# Dioxus - FFCrate

הסבו רכיב RSX ל־JSX ב־Rust. בדקו בנפרד אותות, התאמת נתיבים ופונקציות שרת.

## מיפוי ממשקים

| בטיוטה המקורית | FFCrate |
| --- | --- |
| `rsx!, Element, Props` | `view!, Node` |
| `Signal, use_signal, use_future` | `use_state, Worklet, Resource` |
| `Routable, Navigator, Outlet` | `file_routes!, render_layouts, NavigationStack` |
| `#[server]` | `Services, Scene::view` |
| `WebView, desktop menus` | `WindowSpec, Scene, AccessibleRole` |

## הסבת התכונה

להעביר מסך אחד לאותה נתוני קלט.

### מ־RSX ל־JSX ב־Rust

Pass a title and an urgent flag. Both rows show the title and add Urgent only when the flag is true.

```rust
use dioxus::prelude::*;

#[component]
fn OrderRow(title: String, urgent: bool) -> Element {
    rsx! {
        div {
            span { "{title}" }
            if urgent { span { "Urgent" } }
        }
    }
}
```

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

Toggle the flag and keep the enclosing row identity unchanged.

### אותות, אפקטים ובקשות

שנו את `State` במטפל בעזרת `HookEvent`. התחילו עבודת רקע מהמטפל או מאפקט התקנה והחזירו את התוצאה למסך שביקש אותה.

`use_state.rs`

```rust
use ffcrate::{Node, component, view};

#[component]
fn counter() -> Node {
    let count = use_state(|| 0_u32);
    let add = on_press(|event| {
        count.update(event, |value| value.saturating_add(1));
    });
    view! { <Button action={add} label={format!("Count {}", count.get())} /> }
}
```

**בדיקת השינויים**

הפעילו כמה עדכונים במהירות. צאו מהמסך בזמן בקשה ובדקו שהתגובה אינה מעדכנת מסך אחר.

[תיעוד הדוגמה](/he/libraries/hooks/#api)

### פרמטרים טיפוסיים לנתיב ופריסות

שמרו על הנתיבים הקיימים. התאימו את הנתיב בעזרת `recognize` ופענחו את הפרמטרים לטיפוסי Rust לפני בחירת המסך. שחזרו פריסות מקוננות ושמרו מצב לכל ביקור במחסנית.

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

פתחו נתיב עם מזהה תקין ואז נתיב לא מוכר. חזרו ובדקו את הפריסה המקוננת ואת הטיוטה.

### פונקציות שרת ו־SSR

השאירו עבודה שמיועדת לשרת מאחורי ממשק HTTP. ספקו לסצנה שירות עם מימושים לרינדור בשרת, לבקשות מהדפדפן ולבדיקות.

`services.rs`

```rust
use ffcrate::{Node, hooks::Scope, view};
use std::rc::Rc;

struct WorkspaceName(&'static str);

fn workspace(cx: &mut Scope<'_>) -> Node {
    let label = cx
        .use_service::<WorkspaceName>()
        .map_or("Personal", |name| name.0);
    view! { <Text text={label} /> }
}

fn project(cx: &mut Scope<'_>) -> Node {
    cx.provide_services(
        |services| services.insert(Rc::new(WorkspaceName("Design"))),
        |cx| cx.child("workspace", workspace),
    )
}
```

**בדיקת השינויים**

השוו תגובה מוצלחת ושגיאת שרת בשני הלקוחות. טענו את הדף כש־Wasm מושבת כדי לבדוק את ה־HTML הראשוני.

[תיעוד הדוגמה](/he/libraries/hooks/#api)

### חלונות שולחן עבודה ורינדור ילידי

ערכו רשימה של מסכים שתלויים ב־HTML או CSS של WebView. בנו אותם מחדש מתצוגות FFCrate. הגדירו את החלון הילידי באמצעות `WindowSpec` ואת תפקידי הנגישות על הצמתים.

`desktop.rs`

```rust
use ffcrate::{GlobalId, Node, WindowSpec, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let presented = use_state(|| false);
    let toggle = on_press(|e| presented.update(e, |value| !value));
    let spec = WindowSpec::new("Project inspector", "inspector", 520, 370).custom_chrome(true);

    let window = if *presented.get() {
        view! {
            <Dialog id={GlobalId::new(36)} title={spec.title} on_dismiss={toggle}>
                <Text text={format!("{} × {} · /{}", spec.width, spec.height, spec.route)}/>
            </Dialog>
        }
    } else {
        view! { <Spacer/> }
    };
    view! {
        <Column gap={9.0}>
            <Text text="Secondary window route: inspector" wrap={true}/>
            <Button key={toggle} action={toggle} label="Show window"/>
            {window}
        </Column>
    }
}
```

**בדיקת השינויים**

בדקו שינוי גודל חלון, מיקוד וקנה מידה של התצוגה ב־macOS וב־Windows.

[תיעוד הדוגמה](/he/libraries/desktop/)

40,016 כוכבי GitHub ב 2026-12-04. [מקור אינדיקטור](https://github.com/DioxusLabs/dioxus)

## השוואה ל־FFCrate

### Rust Markup

#### `Dioxus`

‏Dioxus משתמש ב־RSX לעצים של רכיבים ובאותות למצב תגובתי. כלי ה־Full Stack יכולים לחשוף פונקציות שרת ב־Rust.

[תיעוד הפרויקט](https://dioxuslabs.com/learn/0.7/)

#### FFCrate

‏FFCrate משתמש ב־JSX בתוך view! כדי לבנות ערכי Node. השתמשו ב־Scene למתודות תצוגה ועדכון מפורשות או ב־ComponentScene לרכיב פונקציה עם Hooks.

[תיעוד FFCrate](/he/libraries/macros/)

### חלון Native

#### `Dioxus`

Dioxus שולחן העבודה בונה שולחן העבודה UI באמצעות עריכת אינטרנט ב- System WebView.

[תיעוד הפרויקט](https://dioxuslabs.com/learn/0.7/guides/platforms/desktop/)

#### FFCrate

FFCrate מוסיף את מארח ה-Canvas הילידים שלה, חלונות ו-OS פקודות.The הדפדפן DOM נשאר מארח קבוע של אותו עץ.

[תיעוד FFCrate](/he/libraries/desktop/)

## תעדו את ההתנהגות המקורית

השוואת אותות משתנים, קורא-on-render, coroutine, Document APIs ותפקוד השרת. Build a Dioxus נתב קורא מפה.

## הסבת התצוגה

לכתוב את RSX כדי להציג! או Node. לתת את המדינה לסצינה או קובצי FFCrate, עבור רשימה מקושרת להקצות מפתחות לנתונים.

## נתונים ומארח

שרת נפרדת מתפקדת מהלקוח API . Leave a Joint Rust דומיין. הגדר את החבילה עבור המארח בפועל FFCrate ולבדוק את מודולי המערכת.

## השוו בין שתי הגרסאות

בדוק את הקובץ קינון של מסלולים, האחסון של מיקוד לאחר העברת הצומת, את מסגרת SSR הראשונה ואת מספר שיחות מרחוק.

[תיעוד הפרויקט](https://dioxuslabs.com/learn/0.7/)

## ספריות וכלים

- [פקודות טיורי / WebView](/he/migrate/dioxus/tauri/index.md)
- [Playwright](/he/migrate/dioxus/playwright/index.md)
- [wgpu](/he/migrate/dioxus/wgpu/index.md)
- [Dioxus Fullstack](/he/migrate/dioxus/dioxus-fullstack/index.md)
- [Dioxus Laner](/he/migrate/dioxus/dioxus-router/index.md)
