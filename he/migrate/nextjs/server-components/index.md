# תגובה Server Components / Server Actions FFCrate

APIs וסטנדרטים - צריכים להוסיף

## מיפוי ממשקים

| בטיוטה המקורית | FFCrate |
| --- | --- |
| `Server Component, use client` | `DOM SSR, Model, hydration` |
| `Server Action, use server, revalidatePath` | מסמכים ותוצאות |

## הסבת התכונה

בנפרד את זרם RSC, תגי אימות, ומוטציות של UI. Save Server Actions לשרת הישן API , להעביר את הדף למצב ⁇ סטי SSR עבור Wasm .

### עץ השרת ואי הלקוח

להעביר את המודל לציבור ב- HTML.אירועים של לקוחות שייכים Wasm לאחר הידבקות, קוד השרת נשאר קוד שרת.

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

השוואת HTML ללא JS לערכים הראשונים לאחר Wasm שיגור.

[תיעוד הדוגמה](/he/libraries/web/)

### מוטציות וגבולות השרת

השאירו אישור ומוטציות בשרת, תנו לדפדפן רק את החוזה המותר.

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

שלח את ההקלטה ללא ישיבה, ולאחר מכן לחזור עם הנוכחי.

## בדקו את התוצאה

בדוק את עוגיית הזהות, CSRF, מצב פעולה כושל ו-HTML/client באותו קלט.

## במה FFCrate תומך

FFCrate SSR מספק HTML ואינו מבין את פרוטוקול טיסה, Server Actions Wire פרוטוקול, או ISR.

[תיעוד FFCrate](/he/guides/web/) · [מקור ראשוני](https://nextjs.org/docs/app/getting-started/server-and-client-components)
