# FFCrate

הסבו אותות וערכים מחושבים למצב הסצנה ובדקו אילו עדכונים משפיעים על כל תצוגה.

## מיפוי ממשקים

| בטיוטה המקורית | FFCrate |
| --- | --- |
| `createSignal, createMemo` | `use_state, use_memo` |
| `Show, For, Index, props` | משחק Rust ומפתחות יציבים |
| `createEffect, onCleanup, createRoot` | use_effect וניקוי |
| `createResource, Suspense, ErrorBoundary` | Resource<Result<T, E>>, Suspense в view! |
| `Solid Router, useParams, useNavigate` | `file_routes!, recognize, NavigationStack` |

## הסבת התכונה

להעביר מסך אחד לאותה נתוני קלט.

### אותות, memo ו מעקב

Store the search input. Both views filter the same three items using a trimmed, case-insensitive query.

```tsx
import { createMemo, createSignal } from "solid-js";

export function Materials() {
  const [query, setQuery] = createSignal("");
  const items = ["Paper", "Ink", "Cardboard"];
  const matches = createMemo(() =>
    items.filter(item => item.toLowerCase().includes(query().trim().toLowerCase())));
  return <>
    <label>Search materials <input value={query()} onInput={e => setQuery(e.currentTarget.value)} /></label>
    <p>{matches().join(", ")}</p>
  </>;
}
```

`materials.rs`

```rust
use ffcrate::{ActionKind, Node, component, hooks::Scope, view};

#[component]
fn materials(cx: &mut Scope<'_>) -> Node {
    let query = use_state(String::new);
    let edit = on(ActionKind::Change, |e| query.set(e, e.action.value.clone()));
    let filter = query.get().trim().to_lowercase();
    let found = ["Paper", "Ink", "Cardboard"]
        .into_iter()
        .filter(|item| item.to_lowercase().contains(&filter))
        .collect::<Vec<_>>()
        .join(", ");
    view! {
        <View>
            <Field action={edit} label="Search materials" value={query.get()}/>
            <Text text={found}/>
        </View>
    }
}
```

**בדיקת השינויים**

Type PA, then clear the field. Check the same matching items in both versions.

### תגית: For and JSX

בנפרד את החייב לתיעוד מן המחייב לאינדקס.כאשר מיון, הצומת הולך אחרי ההקלטה, כי המפתח נלקח מן המודל.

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

לבדוק את הסוגיה עם עריכה פתוחה.

### תוצאות, שורש וניקוי

הפוך את התלות מפורשות, לרשום את ההשפעה לאחר ביצוע, ולחבר את תוחלת החיים של המשאב במקרה.

`use_effect.rs`

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn editor(cx: &mut Scope<'_>) -> Node {
    let field = use_element_ref();
    use_effect((), move |commands| {
        field.focus(commands);
        None
    });
    view! { <Input reference={field} placeholder="Draft" /> }
}
```

**בדיקת השינויים**

כאשר לא חשוב וחזור, המשאב נפתח בדיוק פעם אחת.

[תיעוד הדוגמה](/he/libraries/hooks/#api)

### המונחים: Suspense and Errors

Завершайте ресурс через Resolve. Укажите fallback в Suspense и прочитайте результат в дочернем узле.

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

בודקים את המתנה, את התשובה הנכונה והשגויה בעמוד אחד.

### ניווט ופרמטרים

שמור על כל כתובת חיצונית וחיפוש ערכי params. עבור הפריסה של הילד, לשמור על אזור ההקשר יציב.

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

לחץ על הקישור, העתק את כתובת ה-URL ופתוח בכרטיסיה ריקה.

37,084 GitHub כוכבים ב 2026-12-04. [מקור אינדיקטור](https://github.com/solidjs/solid)

## השוואה ל־FFCrate

### מנויים וחישובים

#### `SolidJS`

סולידריות נקשרת לאפקטי קריאה על ידי מעקב אחר עדכונים עתירי קנס.

[תיעוד הפרויקט](https://docs.solidjs.com/concepts/intro-to-reactivity)

#### FFCrate

FFCrate מאפשר לך להקליד תמונה ומנוי למדינה החיצונית, ולשמור את החישובים במזכר.חוזה widget נשאר זהה כאשר אתה עובר מן DOM אל המארח.

[תיעוד FFCrate](/he/libraries/hooks/)

### תוכן נדחה

#### `SolidJS`

סולידריות משתמשת במשאבים ושפע לחלקים עמוסים בעץ.

[תיעוד הפרויקט](https://docs.solidjs.com/reference/components/suspense)

#### FFCrate

ב- FFCrate, Suspense מקבל משאבים קלים וסוספיגה.You יכול ליצור ולפתור את ההמתנה מן הרגיל Rust - לוגי של הסצנה.

[תיעוד FFCrate](/he/libraries/hooks/)

## תעדו את ההתנהגות המקורית

אפקטים נפרדים של הדפדפן ו- DOM גישה לנתונים.

## הסבת התצוגה

ליישם את הרכיבים עם נוף! Place ComponentScene גבולות סביב חלקים מעודכנים באופן עצמאי ולהשתמש מפתחות רשימה מפורשת.

## נתונים ומארח

שם קובעי המטענים המהירים ולהעביר את אסימוני ה- Suspense המיוונים.Give the lead a Measure of the Number of s, כפי שהאסטרטגיה המוטבעת היטב שונה.

## השוו בין שתי הגרסאות

חידוש שינוי מהיר בפרמטר המשאבים, ביטול, נפילה ושגיאות מקונן.

[תיעוד הפרויקט](https://docs.solidjs.com/concepts/intro-to-reactivity)

## ספריות וכלים

- [Tailwind CSS](/he/migrate/solidjs/tailwind/index.md)
- [Vite](/he/migrate/solidjs/vite/index.md)
- [טאןStack Query](/he/migrate/solidjs/tanstack-query/index.md)
- [טאן סטרק וירטואלי](/he/migrate/solidjs/tanstack-virtual/index.md)
- [סולידריות Primitives](/he/migrate/solidjs/solid-primitives/index.md)
- [נתב סולידריות](/he/migrate/solidjs/solid-router/index.md)
