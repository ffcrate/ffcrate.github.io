# Field

תנו לשדה תווית, טקסט עזרה והודעת אימות.

פלטפורמות - macOS , Windows והאינטרנט.

[Storybook Controls](/playground/components/field/) · [דוגמה:](/playground/embed/components/field/)

## JSX

```rust
use ffcrate::{ActionKind, Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let note = use_state(String::new);
    let edit = on(ActionKind::Change, |e| note.set(e, e.action.value.clone()));
    view! { <Field key={edit} action={edit} label="Party number" value={note.get().as_str()}/> }
}
```

## דוגמה

```rust
use ffcrate::{ActionKind, Node, component, hooks::Scope, view};

#[component]
fn field(cx: &mut Scope<'_>) -> Node {
    let code = use_state(|| String::from("42"));
    let edit = on(ActionKind::Change, |e| {
        code.set(e, e.action.value.clone())
    });
    let valid = code.get().parse::<u64>().is_ok_and(|n| n > 0);
    view! {
        <Field key={edit} action={edit} label="Project number" required value={code.get().as_str()}
               help={if valid { "The positive whole number" } else { "" }}
               error={if valid { "" } else { "Enter a number more than zero." }}/>
    }
}
```

## שיטות

- `new` (`(u64, u64, impl Into<String>)`) - Key, Change Action andחתימה.
- `value / placeholder` (`impl Into<String>`) - משמעות ורמז בתוך שדה ריק.
- `kind` (`InputKind`) - טקסט, מספריות או לוח שנה קלט ל-DOM.
- `required / read_only / enabled` ( `bool`) - Mandatory, עריכה נגישה והפעלה.
- `help / error` (`impl Into<String>`) - תוצאות של Input או אימות.
- `multiline` ( `() → Field`) - בחר עורך רב-ליין.

### חתימה ומצב

השתמש Field כדי לחתום, להציע ולשגיאה ליד שדה אחד. ב DOM החתימה והתיאור מקושרים אל הפריט ו `required` מועבר לדפדפן.

### משמעות ובדיקה

שחרר את הערך במודל.שלח `error` לאחר הבדיקה.הטעות מחליפה את ההצגה. `InputKind::Number` ו `Date` בחר את סוג השדה בצד אחד ב DOM, והיישום המקומי מאשר את ערך השורה בסצינה.

[Rust API](/api/rust/ffcrate/struct.Field.html)
