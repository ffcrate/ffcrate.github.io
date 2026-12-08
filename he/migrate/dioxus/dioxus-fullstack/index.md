# Dioxus Fullstack - FFCrate

API וסטנדרטים צריכים מתאם

## מיפוי ממשקים

| בטיוטה המקורית | FFCrate |
| --- | --- |
| `#[server], server context, fullstack` | נמל HTTP HTTP ושר |
| `SSR, hydration, server_cached` | DOM SSR ומודל ראשוני |

## הסבת התכונה

Leave Server Rust פועל בנפרד, לייצא אותם דרך כתובת ה-URL הרגילה ו- DTO. לאסוף SSR FFCrate עם אותה תשלום, לבדוק לבנות ולעמוד תאימות של מעמד הלקוחות.

### פונקציות Server ו-Auth

העבר את כתובת ה-URL ואת חוזה הגוף, שמור אישור ועיבוד סטטוס.ממשק אחד מאפשר לך להשתמש בתאים שונים מן ה- SSR והלקוח.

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

לבדוק את היעדר הפגישה ואת חוסר הזמינות של השרת.

### HTML, hydration והנתונים

בחר תמונה ראשונית ציבורית ומפתחות יציבים. Cache בשרת, להגביל את אזור השאילתה או תוכן משותף מאובטח.

`web.rs`

```rust
use ffcrate::{ActionKind, ColorRole, Node, component, hooks::Scope, view, web::Dom};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let title = use_state(|| String::from("Design & review"));
    let change = on(ActionKind::Change, |e| {
        title.set(e, e.action.value.clone())
    });

    let page = view! { <Heading level={2} text={title.get().as_str()}/> };
    let html = Dom::new(&page).html();
    view! {
        <Column gap={10.0}>
            <Field key={change} action={change} label="Heading" value={title.get().as_str()}/>
            {page}
            <Text wrap={true} text={html} color_role={ColorRole::Secondary}/>
        </Column>
    }
}
```

**בדיקת השינויים**

השווה את HTML, התייבשות, ושני מפגשים שונים.

[תיעוד הדוגמה](/he/libraries/web/)

## בדקו את התוצאה

בדוק קובצי Cookie ו- 401, התחברות מחדש, פתח כתובת URL ישירה והתאמה לייבוש.

## במה FFCrate תומך

מנגנון השרת_fn, סידוריזציה אוטומטית ו- Dioxus Server לא מיובא.

[תיעוד FFCrate](/he/guides/web/) · [מקור ראשוני](https://dioxuslabs.com/learn/0.7/essentials/fullstack/)
