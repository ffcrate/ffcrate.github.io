# מארח הווב

רנדרו HTML סמנטי, טפלו בקלט דרך הפעלת Rust/Wasm והגישו נתיבים ציבוריים ללא חיבור.

פלטפורמות - WEB

‏Rust מרנדר את ה־HTML הראשוני ומחשב שינויי DOM מפעולות מאוחרות יותר. בחיבור לקוד, הדפדפן מתחבר ל־DOM הקיים ושומר מפתחות צומת תואמים.

הייצוא הסטטי כולל HTML לנתיבים, Wasm, מניפסט ווב ו־Service Worker. פתחו את Storybook לווב כדי לראות ייצוא עובד.

## התחלה מהירה

Rust wasm32-unknown-unknown · מתוך רשימת שורשים

```sh
./scripts/build-web-storybook.sh
./target/release/ffcrate-web-storybook serve target/storybook-web 127.0.0.1:4387
```

פתח /קונטר/ באתר localhost: 4387.הדף נותן HTML ומתחבר Rust/Wasm כדי לעבד את הקליקים.

## JSX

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

## שימוש

```rust
use ffcrate::{ActionKind, Node, component, hooks::Scope, view, web::Dom};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let title = use_state(|| String::from("Design & review"));
    let change = on(ActionKind::Change, |e| {
        title.set(e, e.action.value.clone())
    });

    let page = view! { <Heading level={2} text={title.get().as_str()}/> };
    let html = Dom::new(&page).html();
    view! {
        <Column gap={8.0}>
            <Field key={change} action={change} label="Heading" value={title.get().as_str()}/>
            <Text wrap={true} text={html}/>
        </Column>
    }
}
```

## Rust API

### רנדרה ופאטצ'י

- [`Dom::html`](/api/rust/ffcrate/web/struct.Dom.html#method.html) - הוא בונה HTML מתוך עץ.
- [`Dom::patches`](/api/rust/ffcrate/web/struct.Dom.html#method.patches) Calculates משתנה יחסית ל-DOM הקודם.
- [`Session::hydrate`](/api/rust/ffcrate/web/struct.Session.html#method.hydrate) - Picks up Server-side HTML על הלקוח.
- [`Session::navigate`](/api/rust/ffcrate/web/struct.Session.html#method.navigate) משנה את המסלול הפעיל בפגישה.

### HTML ו-Export

- [`storybook::html`](/api/rust/ffcrate_web_storybook/fn.html.html) יוצר מעטפת של Storybook עבור נתיב נתון.
- [`storybook::prerendered`](/api/rust/ffcrate_web_storybook/fn.prerendered.html) מפרט את המסלולים של יצוא סטטי.

## הגבלות

- עובדי שירות דורשים HTTPS או לופבאק.הייצואים הסטטיסטיים מראש כוללים נתיבי ידועים.לפרמטרים של השרת, הפעל שרת מובנה Storybook או לחבר את שרת היישום שלך.
