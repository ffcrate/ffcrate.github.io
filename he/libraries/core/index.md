# הליבה של FFCrate

בנו סצנה מתוך המצב, טפלו בפעולות וציירו את העץ ב־Canvas מקומי או ב־DOM של הדפדפן.

macOS: Windows

`Scene::view` בונה עץ צמתים מהמודל. המארח מעביר קלט ל־`Scene::update`, מפעיל פקודות חלון ומצייר את העץ הבא.

השאירו מפתחות צומת קבועים כדי לשמור מיקוד, גלילה ומצב עורך. הליבה תומכת ב־`no_std` עם `alloc`. לוח משובץ צריך מארח לקלט ולציור.

## התחלה מהירה

macOS או Windows · מן השורש של המאגר

```sh
cargo run --locked --offline -p ffcrate --example counter
```

בחלון הפתוח, לחץ על הגדלת המשמעות משתנה במגרש והארח יציג עץ חדש.

## JSX

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let advance = on_press(|event| {
        let count = event.model.number("count").saturating_add(1);
        event.model.set("count", count.to_string());
    });
    let count = cx.model().number("count");

    view! {
        <Column gap={12.0}>
            <Text font_size={20.0} bold={true} text={format!("Completed tasks: {count}")}/>
            <Button key={advance} action={advance} label="Complete task"/>
        </Column>
    }
}
```

## שימוש

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let advance = on_press(|event| {
        let count = event.model.number("count").saturating_add(1);
        event.model.set("count", count.to_string());
    });
    let count = cx.model().number("count");

    view! { <Button key={advance} action={advance} label={format!("Add item · {count}")}/> }
}
```

## Rust API

### המופע והמצב

- [`Scene`](/api/rust/ffcrate/trait.Scene.html) בונה עץ, חל על פעולות, ומקבל אירועי מחזור חיים.
- [`Model`](/api/rust/ffcrate/struct.Model.html) מאחסנת את הערכים והמצב של המרכיבים.
- [`View`](/api/rust/ffcrate/struct.View.html) קובע את החלון ואת הנתיב אליו בנוי העץ.
- [`Action`](/api/rust/ffcrate/struct.Action.html) מספק סוג אירוע, מפתח מטרה, ערך וקואורדינטות.

### חוטים וניגודים

- [`Node`](/api/rust/ffcrate/struct.Node.html) A node של טקסט, מיכל או אלמנט אינטראקטיבי.
- [`Ui`](/api/rust/ffcrate/struct.Ui.html) מודד עץ, תהליכים קלט ומושך דרך Canvas.
- [`Canvas`](/api/rust/ffcrate/trait.Canvas.html) חוזה ציור שהמארח מיישום.

## הגבלות

- כאשר מפתחות, בחר ערכים ייחודיים בתוך החלון.
