# פקדים

בנו טפסים עם שדות מסומנים, כפתורים, מתגים ובורר עם חיפוש.

macOS: Windows

`Field` מציג תווית, עזרה והודעת אימות לצד השדה. שמרו את הערך במודל או במצב הרכיב.

השתמשו ב־`Select` לבחירה יחידה או מרובה עם חיפוש. אפשר לעצב את פקד הפתיחה ואת שורות האפשרויות.

## התחלה מהירה

macOS או Windows · מן השורש של המאגר

```sh
cargo run --locked --offline -p ffcrate-gallery
```

פתח את השער, לשנות את ערך השדה ולחץ על Advance. Select מראה חיפוש ומספר אפשרויות.

## JSX

```rust
use ffcrate::{CheckState, Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let done = use_state(|| false);
    let toggle = on_press(|e| done.update(e, |value| !value));
    let checked = *done.get();

    view! {
        <Column gap={9.0}>
            <Checkbox key={toggle} action={toggle} label="Verify item count" state={checked}/>
            <Checkbox key={12} action={0} label="Part of the operations are ready." state={CheckState::Mixed}/>
            <Checkbox key={13} action={0} label="Project complete" state={true} enabled={false}/>
        </Column>
    }
}
```

## שימוש

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let done = use_state(|| false);
    let toggle = on_press(|e| done.update(e, |value| !value));
    let checked = *done.get();

    view! {
        <Column gap={9.0}>
            <Checkbox key={toggle} action={toggle} label="Draft reviewed" state={checked}/>
            <Text text={if checked { "Ready to submit" } else { "Awaiting review" }}/>
        </Column>
    }
}
```

## Rust API

### כפתורים ומצבים

- גודל [`Button`](/api/rust/ffcrate/struct.Button.html), גרסה, זמינות, טעינה ואזור מגע.
- [`ButtonGroup`](/api/rust/ffcrate/struct.ButtonGroup.html) קבוצה של כפתורים עם פעולות עצמאיות.
- [`Progress`](/api/rust/ffcrate/struct.Progress.html) Measurable scale או ציפייה אינדיקטור.

### שדה ובחירה

- [`Field`](/api/rust/ffcrate/struct.Field.html) שדה עם חתימה, רמז, סוג של קלט וטעייה.
- [`Select`](/api/rust/ffcrate/struct.Select.html) יחיד או מספר אפשרויות, חיפוש ועיצוב משלו.
- [`SelectState`](/api/rust/ffcrate/struct.SelectState.html) בחר, לבקש ולפתוח את התפריט.
- [`Checkbox`](/api/rust/ffcrate/struct.Checkbox.html) דגל עם מדינה נורמלית ואינטגרלית.
- [`RadioGroup`](/api/rust/ffcrate/struct.RadioGroup.html) בחירה בלעדית עם ניווט מקלדת.
- [`Switch`](/api/rust/ffcrate/struct.Switch.html) - מתג כפול.

## הגבלות

- תיאור שגיאה Field מראה את המצב שהיישום קבע.הכללים של צפייה ובאחסון מתבצעים על ידי הסצינה שלך.
