# Form

קבצו שדות ושלחו את הערכים שלהם בפעולת שליחה אחת.

פלטפורמות - macOS , Windows והאינטרנט.

[Storybook Controls](/playground/components/form/) · [דוגמה:](/playground/embed/components/form/)

## JSX

```rust
use ffcrate::{ActionKind, Node, Semantic, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>, field: Node) -> Node {
    let submitted = use_state(|| false);
    let submit = on_press(|e| submitted.set(e, true));
    // Browser submit and the press handler share the submit action ID.
    let submit_dom = cx.on("submit", ActionKind::Submit, |e| submitted.set(e, true));
    view! { <Form action={submit_dom} gap={10.0}>
        {field}
        <Button key={submit} action={submit} label="sending" semantic={Semantic::Submit}/>
        <Text text={if *submitted.get() { "Done" } else { "The Black" }}/>
    </Form> }
}
```

## דוגמה

```rust
use ffcrate::{ActionKind, Node, component, hooks::Scope, view};

#[component]
fn form(cx: &mut Scope<'_>) -> Node {
    let draft = use_state(String::new);
    let sent = use_state(String::new);
    let edit = on(ActionKind::Change, |e| {
        draft.set(e, e.action.value.clone())
    });
    let save = on_press(|e| sent.set(e, draft.get().clone()));
    view! {
        <Form gap={9.0}>
            <Field key={edit} action={edit} label="Comment" value={draft.get().as_str()}/>
            <Button key={save} action={save} label="sending" enabled={!draft.get().trim().is_empty()}/>
            <Text text={format!("Submitted: {}", sent.get())}/>
        </Form>
    }
}
```

## שיטות

- `Node::form` (`() → Node`) - עמודה סמנטית עם טופס HTML.
- `action` (`u64`) - מזהה טופסי אינטרנט.
- `Semantic::Submit` (`Semantic`) - התפקיד של הכפתור ששולח את טופס HTML.

### משלוח

הקלד את המכולת `action` והערה את הכפתור `Semantic::Submit`.בפורמט האינטרנט שולח `ActionKind::Submit`.במקום המקומי Canvas ומקום מקומי מעבדים את הכפתורים `Press` ואת השדה `Submit` בדרכים חד-כיווניות עם אותו סצינת אחסון.

### נתונים וטעויות

כתיבת שורות השדה מ `ActionKind::Change` למודל.כאשר אתה שולח, בדוק את המודל, העביר את השגיאה לתוך ספציפי Field ולשמור את הטקסט שנכנס.

[Rust API](/api/rust/ffcrate/struct.Node.html#method.form)
