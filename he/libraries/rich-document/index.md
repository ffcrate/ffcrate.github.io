# מסמכים ו־Markdown

ערכו טקסט מעוצב ותמונות בתוך השורה במארחים מקומיים. ייבאו וייצאו את תחביר Markdown הנתמך.

macOS - Windows .

`RichDocument` שומר עיצוב, תמונות ועצמים בתוך השורה. העורך המקומי תומך בבחירה ובביטול פעולות.

המרת Markdown כוללת כותרות, רשימות, קישורים, קוד ותמונות. מארח הדפדפן מציג ייצוג טקסטואלי. עריכה חזותית זמינה בעורך המקומי.

## התחלה מהירה

macOS או Windows · מן השורש של המאגר

```sh
cargo run --locked --offline -p ffcrate-gallery
```

פתח טקסט עשיר לצורה ו Markdown לייבוא ויצוא.

## JSX

```rust
use ffcrate::{ActionKind, Node, RichDocument, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let source = use_state(|| String::from("**Ready** for review."));
    let edit = on(ActionKind::Change, |e| {
        source.set(e, e.action.value.clone())
    });
    let document = RichDocument::from_markdown(source.get());

    view! {
        <Column gap={11.0}>
            <Field key={edit} action={edit} label="Markdown" multiline value={source.get().as_str()}/>
            <Text wrap={true} document={document}/>
        </Column>
    }
}
```

## שימוש

```rust
use ffcrate::{ActionKind, Node, RichDocument, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let source = use_state(|| String::from("**Ready** for review."));
    let edit = on(ActionKind::Change, |e| {
        source.set(e, e.action.value.clone())
    });
    let document = RichDocument::from_markdown(source.get());

    view! {
        <Column gap={8.0}>
            <Field key={edit} action={edit} label="Markdown" multiline value={source.get().as_str()}/>
            <Text wrap={true} text={document.plain_text()}/>
        </Column>
    }
}
```

## Rust API

### מסמך ו Markdown

- [`RichDocument`](/api/rust/ffcrate/struct.RichDocument.html) רצף של שברים מעוצבים ואלמנטים פנימיים.
- [`RichDocument::from_markdown`](/api/rust/ffcrate/struct.RichDocument.html#method.from_markdown) יוצר מסמך מ-Agent.
- [`RichDocument::to_markdown`](/api/rust/ffcrate/struct.RichDocument.html#method.to_markdown) ממיר את המסמך בחזרה ל-Rella.
- [`TextStyle`](/api/rust/ffcrate/struct.TextStyle.html) הצורה, הצבע והגודל של השבר.

### עריכה והשקעה

- תפעול [`RichCommand`](/api/rust/ffcrate/enum.RichCommand.html) בהקצאה, עיצוב והיסטוריה.
- [`InlineImage`](/api/rust/ffcrate/struct.InlineImage.html) - נבנה-בתמונה עם גודל, יבול והתאמה.
- [`ImageCrop`](/api/rust/ffcrate/struct.ImageCrop.html) - ctangle trimming in the lobes of the Original image.

## הגבלות

- המארח הסמנטי DOM מפרסם פרויקט טקסט. שימושים מראש של עריכה Canvas. הפריסה הידועה ו- widgets מובנים יש מגבלות בעת ייצוא ב Markdown.
