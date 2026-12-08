# FFCrate

סיקור חלקי

20,936 כוכבי GitHub ב 2026-12-04. [מקור אינדיקטור](https://github.com/sveltejs/kit)

## מיפוי ממשקים

| בטיוטה המקורית | FFCrate |
| --- | --- |
| `+page, +layout, +error` | קובץ_ Paths!, לזהות ולעצור |
| `load, +page.server, actions` | HTTP חוזה, משאבים ודימוי לקוחות |

## הסבת התכונה

הסר +layout / +page, עומס, פעולות ו prerender. דפים לעבור על ידי כתובת URL, טופס פעולות לגבול השרת, פריסה המדינה לבעל הסצינה הבודד.

### קבצים, פריסה וטעויות

שמור את ההגדרות ואת התוכן של הפריסה הכללית.אסים את השרת את הסטטוס HTTP הנכון ואת התוכן של השגיאה.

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

פתח קישור ישיר עם פרמטר תקף ולא חוקי.

### טעינה, יצירת פעולות ו-SSR

הזיזו את ה- SSR להורדה ואת מנהל הטופס באופן עצמאי.ב-UI, מטפלים במפורש בפינוי, בשגיאה ובחזרה.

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

לבדוק את הטופס ללא JS ולאחר הורדת Wasm אם הוא חלק מהמוצר.

## בדקו את התוצאה

השווה הגשת ללא JS ו- SPA, שגיאות אימות, הפניית מעמד, וחזרות.

## במה FFCrate תומך

עומס SvelteKit ועיבוד פעילות השרת לא ניתן להחליף באופן אוטומטי.

[תיעוד FFCrate](/he/guides/web/) · [מקור ראשוני](https://svelte.dev/docs/kit/introduction)
