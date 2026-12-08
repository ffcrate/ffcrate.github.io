# FFCrate

ארכיון תגיות: Partial Cover

1,333 כוכבי GitHub ב 2026-12-04. [מקור אינדיקטור](https://github.com/solidjs/solid-router)

## מיפוי ממשקים

| בטיוטה המקורית | FFCrate |
| --- | --- |
| `Router, Route, useParams` | כתובת: LayoutMatch and Match: |
| `useNavigate, query, action` | תגית: Transition and HTTP Contract |

## הסבת התכונה

השווה את תבנית ה-URL, פרמטרים וקבצי נתונים. הורד את הנתונים בנפרד מבניין העץ ותקן את הבקשות התלויות על שינוי מפתח המסלול.

### כביש, פרמס ופריסה

שמור פלחים דינמיים ו-Fallback. צור פריסה גנרית נפרדת מדפים שזקוקים לדראפט הציל.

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

פותח את כתובת ה-URL ישירות, ולאחר מכן לשנות את מסלול הילד.

### פעילויות קוויריות וניווט

בדוק את התוצאה המעודכנת של המקור עם מפתח המסלול.You יכול לבטל את הבקשה הישנה, אבל UI עדיין בודק את התעודה.

`query_result.rs`

```rust
#[derive(Default)]
struct Query<T> {
    active: u64,
    result: Option<Result<T, String>>,
}

impl<T> Query<T> {
    fn start(&mut self) -> u64 {
        self.active += 1;
        self.active
    }

    fn finish(&mut self, ticket: u64, result: Result<T, String>) -> bool {
        if self.active != ticket {
            return false;
        }
        self.result = Some(result);
        true
    }
}
```

**בדיקת השינויים**

לחזור בזמן הטעינה.

## בדקו את התוצאה

בדוק את המעבר הקן עם האפשרות, לבטל את ההורדה הקודמת ו-SSR ישיר.

## במה FFCrate תומך

מעקב משאבי עדין ועומס של נתב סולידריות יש סמנטיה משלהם.

[תיעוד FFCrate](/he/libraries/routing/) · [מקור ראשוני](https://docs.solidjs.com/solid-router)
