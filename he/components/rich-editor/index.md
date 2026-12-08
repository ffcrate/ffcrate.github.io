# עורך RichDocument

ערכו טקסט מעוצב ועצמים בשורה בשדה טקסט מקומי.

הפלטפורמות הן macOS, Windows ו- Canvas/Wasm.

[Storybook Controls](/playground/components/rich-editor/) · [דוגמה:](/playground/embed/components/rich-editor/)

## JSX

```rust
use ffcrate::{Node, RichDocument, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>, document: RichDocument) -> Node {
    let editor = cx.action("editor");
    view! { <TextArea key={editor} document={document} height={132.0}/> }
}
```

## דוגמה

```rust
use ffcrate::{Node, RichDocument, TextStyle, hooks::Scope, view};

fn rich_editor(_cx: &mut Scope<'_>) -> Node {
    let document = RichDocument::new()
        .span(
            "Project Atlas",
            TextStyle {
                bold: Some(true),
                size: Some(17.0),
                ..TextStyle::default()
            },
        )
        .text("\nAdd a note to the draft.");
    view! {
        <TextArea key={25} height={110.0} document={document}
                  accessible_name="Formated note"/>
    }
}
```

## שיטות

- `span` ( `(text, TextStyle)`) - ragment with color, גודל ופורמט.
- `image / widget` (`InlineImage / (Node, Size and text)`) – תמונה או צומת שרירותי בתוך קו.
- `Node::document` (`RichDocument`) - מצורף מסמך לשדה קלט או צומת טקסט.

### טקסט ונושאים מוטבעים

שלח למעריך מסמך עם פרקים רגילים ופורמט. `InlineImage` חוסך את גודל, מצב צורה ואזור חיתוך. `widget` מזין את העמודים ומספר את גודלו ואת החתימה.

### עיסוי ושמירה

שמור את התמונה `RichChange` יחד עם נתוני הדו"ח.הפקודים `RichCommand` מיושמים על הבעיה ועריכה את המסמך.התנועות של הבעיה נחשבות ב- UTF-8 ביטים של טקסט לוגי.

[Rust API](/api/rust/ffcrate/struct.RichDocument.html)
