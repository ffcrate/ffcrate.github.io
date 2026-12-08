# Next.js → FFCrate

הסבו כתובת אחת ותעדו אילו נתונים באים מהשרת ואילו פעולות רצות בדפדפן.

## מיפוי ממשקים

| בטיוטה המקורית | FFCrate |
| --- | --- |
| `app/page.tsx, [id], layout.tsx` | `file_routes!, recognize, render_layouts` |
| `Server / Client Components, hydration` | DOM Session, Server image |
| `use server, route.ts, cookies` | HTTP שרת החוזה ו- UI Fiter |
| `fetch cache, revalidateTag, router.refresh` | כללי מטמון ופסילה מפורשים |
| `output: export, middleware, redirects` | FFCrate ו-HTTP routing |

## הסבת התכונה

להעביר מסך אחד לאותה נתוני קלט.

### דף אינטרנט, דינמיות ו-Liout

Keep the public route and pass the matched id into the page. Both views render the same heading from that parameter.

```tsx
export default async function OrderPage(
  { params }: { params: Promise<{ id: string }> },
) {
  const { id } = await params;
  return <h1>Order {id}</h1>;
}
```

`route_title.rs`

```rust
fn order_page(id: &str) -> ffcrate::Node {
    ffcrate::view! { <Heading level={1} text={format!("Order {id}")}/> }
}
```

**בדיקת השינויים**

Open /orders/42 with the route registered. Verify the heading Order 42 and separately check the host's missing-route response.

### SSR, Customer Boundaries and Hydration

הזיזו את בניין ה-HTML מבוסס מודל ותנו ללקוח את אותם האירועים הציבוריים.אירועים שלCustomer לרוץ לאחר הורדת Wasm.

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

השווה ראשי והנתונים לפני JS ולאחר ההייבשות, כולל הגנה.

[תיעוד הדוגמה](/he/libraries/web/)

### פעולות Server ומטפלים בתוואי

השאירו מוטציות בשרת, ישיבה והרשאה בשרת, מטפלים במעמד HTTP וטעית יישום, ולהעביר את התמונה באופן מאובטח ל-SSR.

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

בדוק 401, 403, סכסוך שיא והמסלול הפתוח.

### Fetch, Revalidate and Relevance

תעדו אילו מפתחות ואירועים מרעננים את נתוני השרת ואת תצוגת הדפדפן. דחו תשובות ישנות ופסלו את מטמון השרת במפורש.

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

לאחר הקלטת, לעדכן רק את ההזמנה והמבחן הרצויים לתגובה מאוחרת.

### סטטינים, SPA ושחרור

תוכן סטטי נפרד, נתוני משתמשים ו-Proxies.חסוך הפניות וקודי סטטוס שבהם השרת משרת אותם.

**בדיקת השינויים**

לכבות את הרשת לאחר הביקור הראשון שלך ורק לבדוק את הדפים הציבוריים המוסכמים.

[תיעוד הדוגמה](/he/libraries/web/)

143,948 כוכבי GitHub ב 2026-12-04. [מקור אינדיקטור](https://github.com/vercel/next.js)

## השוואה ל־FFCrate

### HTML וסצנת הלקוח

#### `Next.js`

Next.js משלב שרתים ורכיבי לקוח סביב מסלולים ופריסות App נתב.

[תיעוד הפרויקט](https://nextjs.org/docs/app/getting-started/server-and-client-components)

#### FFCrate

FFCrate משתמשת Rust אחד - סצנה מסוג עבור שרת HTML ו- Customer DOM.המסך ניתן להעלות אותו במארח יליד עם מתאם HTTP נפרד.

[תיעוד FFCrate](/he/guides/web/)

### הכנת Web Artefact

#### `Next.js`

Next.js תומך בייצוא נתיב סטטי וכללי האסיפה הקנייניים.

[תיעוד הפרויקט](https://nextjs.org/docs/app/guides/static-exports)

#### FFCrate

FFCrate חבילות מסלולים סטטיים, Wasm , Assets ו- Service Worker, ועבור פרויקט פשוט, הם יכולים להיות מארחים על אירוח סטטי.

[תיעוד FFCrate](/he/libraries/web/)

## תעדו את ההתנהגות המקורית

Invent App/Pages Router, RSC, Server Actions, קובצי Cookie, ISR ו- Midware. Set Headers ו-HTML עבור כתובת URL ציבורית אחת.

## הסבת התצוגה

הפעל את כתובת ה-URL שנבחרה באמצעות השרת/proxy לדף FFCrate SSR.הזיזו את הרכיבים המשותפים ל- Scene.The State First להפוך מושגת באמצעות אותה חוזה שמעצמות Wasm.

## נתונים ומארח

Leave Server Actions, Revalidation, עיבוד הפעלה ו- API מפתח בשכבה השרת, prefetch במפורש, יצוא סטטי וגבולות נתונים מותאמים אישית.

## השוו בין שתי הגרסאות

השוואת מעמד וראשיים, כתובת URL ישירה פתוחה ללא JS, hydration, הפניה אישור, מצב לא מקוון עבור משאבי ציבור בלבד.

[תיעוד הפרויקט](https://nextjs.org/docs/app/guides/migrating)

## ספריות וכלים

- [Playwright](/he/migrate/nextjs/playwright/index.md)
- [Tailwind CSS](/he/migrate/nextjs/tailwind/index.md)
- [תגובה נתב](/he/migrate/nextjs/react-router/index.md)
- [טאןStack Query](/he/migrate/nextjs/tanstack-query/index.md)
- [Zod](/he/migrate/nextjs/zod/index.md)
- [SWR](/he/migrate/nextjs/swr/index.md)
- [תגובה Server Components / Server Actions](/he/migrate/nextjs/server-components/index.md)
- [פלטפורמת Vercel](/he/migrate/nextjs/vercel/index.md)
