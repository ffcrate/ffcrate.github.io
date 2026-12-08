# כלי האריזה

ארזו אפליקציה כארכיון נייד, כמתקין מקוון קטן או כמתקין מלא לשימוש בלי רשת.

macOS - Windows .

הארכיון הנייד כולל את האפליקציה והמשאבים. המתקין המקוון מוריד את החבילה החתומה. המתקין הלא מקוון כולל אותה.

ממשק ההתקנה מציג את המקור שנבחר, ההורדה, האימות וההתקנה. הוסיפו טקסט רישיון אם החבילה צריכה אותו.

## התחלה מהירה

מהשורש של המאגר

```sh
cargo run --locked --offline -p ffcrate-pack --bin ffcrate-pack -- --help
```

הדו"ח מראה את מטרות ההרכבה, פורמטים משלוח ופרמטרים חתימה.הדוגמה למטה אוספת נייד ללא רשת.

## JSX

```rust
use ffcrate::{ColorRole, Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let format = use_state(|| 0_usize);
    let change = on_press(|e| format.update(e, |i| (i + 1) % 3));
    let (name, files) = [
        ("Portable", "Application and assets"),
        ("Online", "Installer and mirror URLs"),
        ("Offline", "Installer, index and signed package"),
    ][*format.get()];

    view! {
        <Column gap={8.0}>
            <Text text={name} bold={true}/>
            <Text text={files} wrap={true} color_role={ColorRole::Secondary}/>
            <Button key={change} action={change} label="Next format"/>
        </Column>
    }
}
```

## שימוש

```rust
use ffcrate::{ColorRole, Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let format = use_state(|| 0_usize);
    let change = on_press(|e| format.update(e, |i| (i + 1) % 3));
    let (name, files) = [
        ("Portable", "Application and assets"),
        ("Online", "Installer and mirror URLs"),
        ("Offline", "Installer, index and signed package"),
    ][*format.get()];

    view! {
        <Column gap={8.0}>
            <Button key={change} action={change} label={name}/>
            <Text text={files} wrap={true} color_role={ColorRole::Secondary}/>
        </Column>
    }
}
```

## Rust API

### פורמט

- [`Delivery`](/api/rust/ffcrate_pack/enum.Delivery.html) Online מוריד את החבילה המוכנה, לא מקוון מכיל אותה בפנים.
- [`Manifest`](/api/rust/ffcrate_pack/struct.Manifest.html) Configuration of Installer, מראות וחתימות.
- [`Manifest::decode`](/api/rust/ffcrate_pack/struct.Manifest.html#method.decode) - Disa להרכיב את התצורה מהתוכן של החבילה.

### הכנת ההתקנה

- [`read_license`](/api/rust/ffcrate_pack/fn.read_license.html) - קורא את הטקסט האופציונלי של הרישיון.
- [`stage_offline`](/api/rust/ffcrate/ota/fn.stage_offline.html) בודקת את החבילה שנבנתה לפני ההתקנה.

## הגבלות

- חתימה של חבילות מקומיות משתמשת בכלים macOS או Windows. הנייד נאסף ללא לשים את האינדקס על השרת.
