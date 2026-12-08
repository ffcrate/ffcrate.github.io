# Nuxt ו Nitro: FFCrate

סיקור חלקי

61,190 GitHub: Nuxt כוכבים ב 2026-12-04. [מקור אינדיקטור](https://github.com/nuxt/nuxt)

## מיפוי ממשקים

| בטיוטה המקורית | FFCrate |
| --- | --- |
| `pages, layouts, route middleware` | כתובת: LayoutMatch and Accessאימות |
| `server/api, useFetch, runtimeConfig` | HTTP Service ו-SSR Data |

## הסבת התכונה

דפי אינטרנט נפרדים / עיכובים, אמצעי זהירות, קווי שרת ועומס.הזיזו את עץ הדפדפן בנפרד. Nitro HTTP ודרכי השרת ניתן לשמור מאחורי API יציב.

### דפים, פריסות ופרסומות

התאמת קטעים דינמיים ופריסת נפילה. Navigate ואישור הבקשה בגבולות המקוריים שלהם.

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

לבדוק כניסה ישירה ללא ישיבה ועומס לאחר אישור.

### Nitro, עומס וסוגים כלליים

שמור את נילטרו כל עוד יש לך את הצרכנים שלה, תן ללקוח רק תצורה ציבורית ותגובה של סטטוס מוסכם.

`http_client.rs`

```rust
use std::{collections::BTreeMap, time::Duration};

struct Request {
    method: &'static str,
    path: String,
    headers: BTreeMap<&'static str, String>,
    body: Vec<u8>,
    timeout: Duration,
}

struct Response {
    status: u16,
    body: Vec<u8>,
}

#[derive(Debug, PartialEq, Eq)]
enum Error {
    Transport(String),
    Status(u16),
}

// Supply an OS or browser adapter with your request/response semantics.
trait Http {
    fn send(&self, request: Request) -> Result<Response, String>;
}

fn load_order(http: &dyn Http, id: u64, token: &str) -> Result<Vec<u8>, Error> {
    let response = http
        .send(Request {
            method: "GET",
            path: format!("/api/orders/{id}"),
            headers: BTreeMap::from([
                ("accept", "application/json".to_owned()),
                ("authorization", format!("Bearer {token}")),
            ]),
            body: Vec::new(),
            timeout: Duration::from_secs(8),
        })
        .map_err(Error::Transport)?;
    match response.status {
        200..=299 => Ok(response.body),
        status => Err(Error::Status(status)),
    }
}
```

**בדיקת השינויים**

השווה את מצב SSR, גוף ופניית נתיבים ישנים וחדשים.

## בדקו את התוצאה

השווה את התשובה ללא JS, SEO, הפניה, TTL, היסטוריה לפני סיום, ו pre-render עבור נתיבים דינמיים.

## במה FFCrate תומך

FFCrate SSR ויצוא סטטי זמינים, Nitroמיילדותware ומערכת סידוריזציה אוטומטית מדינת שרת לא מוחלשת.

[תיעוד FFCrate](/he/guides/web/) · [מקור ראשוני](https://nuxt.com/docs)
