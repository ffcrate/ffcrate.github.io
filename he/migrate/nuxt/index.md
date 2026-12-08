# FFCrate

בחרו נתיב Nuxt ושמרו על אופן הרינדור, הנתונים ההתחלתיים והכתובת.

## מיפוי ממשקים

| בטיוטה המקורית | FFCrate |
| --- | --- |
| `pages/[id].vue, NuxtLayout, useRoute` | `file_routes!, LayoutMatch, recognize` |
| `useAsyncData, refreshNuxtData` | משאבים, רצף של בקשות |
| `server/api, runtimeConfig, routeRules` | HTTP API ותצורת השרת |
| `defineNuxtPlugin, useState, route middleware` | שירותים, Scope, Itinerary Policy |
| `ClientOnly, payload, prerender` | מפגש DOM, מודל ראשוני, נפילה |

## הסבת התכונה

להעביר מסך אחד לאותה נתוני קלט.

### דפים, פריסות ו params

Keep the public route and pass the matched id into the page. Both views render the same heading from that parameter.

```vue
<script setup lang="ts">
const route = useRoute();
</script>

<template>
  <h1>Order {{ route.params.id }}</h1>
</template>
```

`route_title.rs`

```rust
fn order_page(id: &str) -> ffcrate::Node {
    ffcrate::view! { <Heading level={1} text={format!("Order {id}")}/> }
}
```

**בדיקת השינויים**

Open /orders/42 with the route registered. Verify the heading Order 42 and separately check the host's missing-route response.

### שימוש בנתונים ונתונים רלוונטיים

לקבוע את הפרמטרים המרכזיים, את הרגע של הירי הראשוני ואת ההתנהגות של הבקשה החוזרת.אחסן את החתימה של המבצע הנוכחי במודל המסך.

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

משנה את ההגדרה לפני השלמת הבקשה, ולאחר מכן לחכות לשתי התשובות.

### מידע על Nitro ו- Server

השאירו את המשתנים בסביבה הפנימית בשרת, שלחו את ההקרנה הציבורית ל- UI ציין את הסטטוס, הראשים והגוף של כל נתיב.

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

לוודא את ה- 401 ואת משחק ההפניה והבנייה הציבורית אינה מכילה משתנים לשרת.

### Plugins, Status and Middleware

להעביר את הזריקות ל- Rust שירותים בנפרד מקור המדינה עבור SSR. לבצע בדיקות אבטחה במארח הנכון ובשרת.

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

המונחים: API במבחן ובדוק את האישורים השונים.

[תיעוד הדוגמה](/he/libraries/hooks/#api)

### רגיעה ו pre-rendering

רק התחל פונקציות של הלקוח לאחר הגדלה.הכתובות הציבוריות עם אותה שפה ונתונים שהדפדפן יקרא.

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

בדוק את אותן החתימות לפני ואחרי Wasm מעבר ישיר כאשר הרשת לקויה.

[תיעוד הדוגמה](/he/libraries/web/)

61,190 כוכבי GitHub ב 2026-12-04. [מקור אינדיקטור](https://github.com/nuxt/nuxt)

## השוואה ל־FFCrate

### דפי HTML וקובץ

#### `Nuxt`

Nuxt קישורים דפים, פריסות, ו-SSR עומסים במערכת אקולוגית Vue יחיד.

[תיעוד הפרויקט](https://nuxt.com/docs)

#### FFCrate

FFCrate קישורים מסוג Rust מסלולים לסצנות ומייצרים את אותו ממשק עבור Native ו- Web. ייבוא HTML וhydration זמינים עבור האינטרנט.

[תיעוד FFCrate](/he/guides/web/)

### המעבר בין מסכים

#### `Nuxt`

Nuxt שומרת על פריסה משותפת והעלאה של נתוני נתיב באמצעות ה- composables שלה.

[תיעוד הפרויקט](https://nuxt.com/docs/4.x/getting-started/data-fetching)

#### FFCrate

FFCrate מאחסן צילום מסך בניווטStack ומאפשר הפרדה בין מודל נקי, מברשות ומארח יחיד.

[תיעוד FFCrate](/he/libraries/routing/)

## תעדו את ההתנהגות המקורית

כתוב דפים, כללי נתיב, נקודות קצה ניטרו, השתמש בנתונים, עומס תשלום, ופניית השרת עבור דף אחד.

## הסבת התצוגה

התאמת הדפים ל- FFCrate נתב קובץ. תן את ה- HTML מן FFCrate SSR מארח את אותו מקור וליצור את אותה התמונה העיקרית עבור DOM / Wasm.

## נתונים ומארח

הסר את שרת Nuxt / Api לשירות HTTP הישן או החוזה, שמירה על צ'נג ו Headers. בנפרד דפדפן ושרת המדינה, לעדכן נתונים וטיפול שגיאה.

## השוו בין שתי הגרסאות

לבצע שאילתות עם וללא עוגיות, להשוות את המעבר לפני המסירה והלקוח, לשחק עומס תשלומים stale ו- TTL תפוגה.

[תיעוד הפרויקט](https://nuxt.com/docs)

## ספריות וכלים

- [Tailwind CSS](/he/migrate/nuxt/tailwind/index.md)
- [Nuxt ו Nitro](/he/migrate/nuxt/nuxt/index.md)
- [המונחים:](/he/migrate/nuxt/vitest/index.md)
- [Pinia](/he/migrate/nuxt/pinia/index.md)
- [Vue Laner](/he/migrate/nuxt/vue-router/index.md)
- [Vue I18n](/he/migrate/nuxt/vue-i18n/index.md)
