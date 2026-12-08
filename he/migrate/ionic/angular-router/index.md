# FFCrate

ארכיון תגיות: Partial Cover

7,426,634 npm - @angular / נתב הורדות עבור 2026-11 - 2026-1202. [מקור אינדיקטור](https://api.npmjs.org/downloads/point/2026-11-26:2026-12-02/@angular/router)

## מיפוי ממשקים

| בטיוטה המקורית | FFCrate |
| --- | --- |
| `Routes, :id, RouterOutlet` | `file_routes!, recognize, layout` |
| `canActivate, resolve, Router.navigate` | אימות הדדי, משאבים, מעבר |

## הסבת התכונה

הזיזו את עץ הכביש, השומרים, הפתר והיציאה לדרכים מטיפוס וחלון/סטאק. שכבת האישור צריכה לדעת את המסלול המשוחזר ולהתמודד עם ניווט בעת עדכון הפגישה.

### סודיות וקן

להעביר קטעים וסדר 404. מעבדי שאילתת חלק מה-URL, פרמטרים של נתיב סוג.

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

פתח את כתובת ה-URL המצורפת ישירות ובדוק את הפריסה.

### משמר, פותר ומפנה

שמור את ההרשאות ואת ההורדה החובה עד מוכן, וליישם את התוצאה רק במקרה התוואי הפעיל.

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

מבטלת את המעבר הממושך ובדוק כי הסצנה הקודמת שרדה.

## בדקו את התוצאה

בדוק את ה- CanDeactivate עבור טופס, כתובת ה-URL הקן, עומס מחדש על SSR, והפניה לאחר הכניסה.

## במה FFCrate תומך

מודולי כביש Angular ו- DI שומרים אינם מבוצעים ב- Rust.

[תיעוד FFCrate](/he/libraries/routing/) · [מקור ראשוני](https://angular.dev/guide/routing)
