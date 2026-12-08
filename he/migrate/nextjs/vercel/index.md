# FFCrate

שירות - צריך מתאם

## מיפוי ממשקים

| בטיוטה המקורית | FFCrate |
| --- | --- |
| `vercel.json, rewrites, output` | המונחים: HTTP |
| `Serverless Functions, Edge, env` | קצה השרת ותצורה |

## הסבת התכונה

זיהוי קצה / Node Runtime, ראשים, הפניות ודרכים של נכסים ציבוריים. יצוא סטטי יכול להיות מתארח על אירוח סטטי, SSR לרוץ עם השירות שלך עם אותו כתובת URL.

### אירוח, סטטיים והפניות

שמור את הנתיב הקנטוןי וכתוב מחדש עבור SPA SSR מטפל במקום שבו הוא יכול לבצע את מארח היישום.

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

פתח נתיב עמוק ללא מעבר קודם.

[תיעוד הדוגמה](/he/libraries/web/)

### פונקציות Server וסודות

השאירו את התצורה של השרת רק בריצה ולבדוק API ללא קשר ל- UI.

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

לבדוק את הבקשה הקרה ולוודא שאין סודות ביצוא הלקוחות.

## בדקו את התוצאה

בדוק עבור Rewrite Fallback, תוכן-Type WasM, cache-control, ניתוק רשת וקישורים ישירים.

## במה FFCrate תומך

Vercel-specific SSR/edge Runtime API ו- ISR נותרו בגיבוי הקיים.

[תיעוד FFCrate](/he/guides/web/) · [מקור ראשוני](https://vercel.com/docs)
