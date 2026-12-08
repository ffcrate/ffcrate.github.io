# Markdown

המירו בלוקים ועיצוב בתוך השורה בין Markdown נתמך ל־RichDocument, בשני הכיוונים.

פלטפורמות - Transform Over Allפלטפורמות.A דוגמה לעורך ב- Canvas/ Wasm .

[Storybook Controls](/playground/components/markdown/) · [דוגמה:](/playground/embed/components/markdown/)

## JSX

```rust
use ffcrate::{Node, RichDocument, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>, source: &str) -> Node {
    let document = use_memo(source.to_owned(), || RichDocument::from_markdown(source));
    view! { <Text document={(*document).clone()} wrap={true}/> }
}
```

## דוגמה

```rust
use ffcrate::{ActionKind, Node, RichDocument, component, hooks::Scope, view};

#[component]
fn markdown(cx: &mut Scope<'_>) -> Node {
    let source = use_state(|| String::from("**Project Atlas**\n\nThe draft is ready."));
    let edit = on(ActionKind::Change, |e| {
        source.set(e, e.action.value.clone())
    });
    let document = RichDocument::from_markdown(source.get());
    view! {
        <Column gap={10.0}>
            <Field key={edit} action={edit} label="Markdown" multiline value={source.get().as_str()}/>
            <Text document={document}/>
        </Column>
    }
}
```

## שיטות

- `from_markdown` ( `&str → RichDocument`) - קורא אלמנטים כורים.
- `to_markdown` (`&self → String`) - שומרת על ייצוג טקסטי נייד.

### ייבוא ויצוא

השתמש Markdown עבור כותרות, רשימות, קישורים, מניות ותמונות.בדוגמה, טקסט המקור משנה את המסמך בשדה התחתון.

### שמירה על המסמך

שמור את RichDocument המקורי כדי לשמור צבעים, גודל טקסט, ויג'טים מובנים, או צמחים תמונה.

[Rust API](/api/rust/ffcrate/struct.RichDocument.html#method.from_markdown)
