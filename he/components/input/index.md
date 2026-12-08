# Input

ערכו שורת טקסט ושלחו שינויים לסצנה.

פלטפורמות - macOS , Windows והאינטרנט.

[Storybook Controls](/playground/components/input/) · [דוגמה:](/playground/embed/components/input/)

## JSX

```rust
use ffcrate::{ActionKind, Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let value = use_state(String::new);
    let edit = on(ActionKind::Change, |e| value.set(e, e.action.value.clone()));
    view! { <Input key={edit} action={edit} text={value.get().as_str()} placeholder="Find an order."/> }
}
```

## דוגמה

```rust
use ffcrate::{ActionKind, Node, component, hooks::Scope, view};

#[component]
fn input(cx: &mut Scope<'_>) -> Node {
    let query = use_state(String::new);
    let edit = on(ActionKind::Change, |e| {
        query.set(e, e.action.value.clone())
    });
    view! {
        <Column gap={9.0}>
            <Input key={edit} action={edit} accessible_name="Find a project" placeholder="Project" text={query.get().as_str()}/>
            <Text text={format!("Search: {}", query.get())}/>
        </Column>
    }
}
```

## שיטות

- `key / action` ( `u64`) - מפתח עורך בולט וזיהוי אירועים.
- `text / placeholder` (`impl Into<String>`) - משמעות בבניית הסצנה ורמז בשדה ריק.
- `document` ( `RichDocument`) - תוכן מתואם ב- Native ו- Canvass.

### משמעות קצרה

השתמש במספר ההזמנה, החיפוש והערה חד צדדית.שלח `key` ו `action`, כך שהעריכה מתמקדת ומעודכנת את שדה הדוגמאות הנדרש.

### שם ואירוע

הוסף `accessible_name` או השתמש Field עם חתימה גלויה כאשר כיוון הסצנה מקבלת `ActionKind::Change` עם הטקסט ב `Action::value`.

[Rust API](/api/rust/ffcrate/struct.Node.html#method.input)
