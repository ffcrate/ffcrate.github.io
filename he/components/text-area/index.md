# TextArea

ערכו כמה שורות. העורך גדל עד לגובה שהוגדר ואז גולל טקסט ארוך בתוכו.

פלטפורמות - macOS , Windows והאינטרנט.

[Storybook Controls](/playground/components/text-area/) · [דוגמה:](/playground/embed/components/text-area/)

## JSX

```rust
use ffcrate::{ActionKind, Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let comment = use_state(String::new);
    let edit = on(ActionKind::Change, |e| comment.set(e, e.action.value.clone()));
    view! { <TextArea key={edit} action={edit} height={120.0} text={comment.get().as_str()}/> }
}
```

## דוגמה

```rust
use ffcrate::{ActionKind, Node, component, hooks::Scope, view};

#[component]
fn text_area(cx: &mut Scope<'_>) -> Node {
    let note = use_state(|| String::from("Review the layout\nCheck the item count"));
    let edit = on(ActionKind::Change, |e| {
        note.set(e, e.action.value.clone())
    });
    view! {
        <Column gap={8.0}>
            <Field key={edit} action={edit} label="Note of" multiline value={note.get().as_str()}/>
            <Text text={format!("Lines: {}", note.get().lines().count())}/>
        </Column>
    }
}
```

## שיטות

- `height` ( `f32`) - גובה ראשוני של האזור הרב-ליין.
- `text / document` ( `String / RichDocument`) - תוכן ראשוני רגיל או פורמט.
- `action` (`u64`) - עדכון קו ואירוע של עורך על ידי מפתח.

### הכניסה ארוכה

Select TextArea עבור הערות רב-עונות ערך מעודכן דרך `Change`.בפורמט, השתמש בכפתור שליחת נפרד כדי להשאיר את Enter שורה חדשה.

### תסריט פורמטי

עובר `RichDocument` עבור טקסט פורמט, קישורים, ונושאים מוטבע בקנבוס או סצנה מקומית.

[Rust API](/api/rust/ffcrate/struct.Node.html#method.text_area)
