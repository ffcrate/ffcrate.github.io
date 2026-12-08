# פקודות מאקרו לסימון

כתבו עץ JSX ב־Rust. מחלקות עזר והצהרות נתיבים נבדקות בזמן הידור.

macOS: Windows

`view!` מרחיב תגיות ומאפייני JSX לקריאות Rust. בתוך סוגריים מסולסלים כותבים Rust רגיל.

`classes!` בודק שמות מחלקות בזמן הידור. `#[component]` נותן שמות לתאי Hook מהמשתנים שאליהם הם קשורים. `file_routes!` בונה טבלת נתיבים מקבצים.

## התחלה מהירה

macOS או Windows · מן השורש של המאגר

```sh
cargo run --locked --offline -p ffcrate --example counter
```

הדוגמה המוכנה של דוגמאות/counter.rs אוספת סימן דומה JSX ומציגה מצב חי.

## JSX

```rust
use ffcrate::{Node, classes, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let ready = use_state(|| false);
    let toggle = on_press(|e| ready.update(e, |value| !value));
    let (rules, text) = if *ready.get() {
        (classes!("bg-accent text-on-accent"), "Report is ready")
    } else {
        (classes!("bg-control text-primary"), "Draft report")
    };

    view! {
        <Pressable key={toggle} action={toggle} class="p-3 rounded-lg">
            <Text text={text} class={rules} padding={12.0} radius={8.0}/>
        </Pressable>
    }
}
```

## שימוש

```rust
use ffcrate::{Node, classes, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let ready = use_state(|| false);
    let toggle = on_press(|e| ready.update(e, |value| !value));
    let (rules, text) = if *ready.get() {
        (classes!("bg-accent text-on-accent"), "Report is ready")
    } else {
        (classes!("bg-control text-primary"), "Draft report")
    };

    view! {
        <Pressable key={toggle} action={toggle} class="p-3 rounded-lg ripple">
            <Text text={text} class={rules} padding={8.0} radius={6.0}/>
        </Pressable>
    }
}
```

## Rust API

### סימן וסגנון

- [`view!`](/api/rust/ffcrate/macro.view.html) אוסף מכולות, בקרות בנויות ושכבות בתגי JSX.
- [`classes!`](/api/rust/ffcrate/macro.classes.html) - בודק את הכלים ומחזיר קבוצה של כללים.

### מרכיבים ודרכים

- [`component`](/api/rust/ffcrate_macros/attr.component.html) - קישורים לשמות חריצים ומרשם את השם DevTools.
- [`file_routes!`](/api/rust/ffcrate/macro.file_routes.html) יוצר שולחן נתיב מקבצים בשלב ההרכבה.

## הגבלות

- ההסתמכות על מקרו מגיעה דרך ffcrate.תכונות וקטגוריות נבדקות בעת איסוף המקור.
