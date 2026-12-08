# المستندات وMarkdown

حرّر النص المنسّق والصور المضمّنة في السطر على المضيفات الأصلية. استورد صيَغ Markdown المدعومة وصدّرها.

منابر - macOS Windows

يخزّن `RichDocument` التنسيق والصور والعناصر المضمّنة. يدعم المحرّر الأصلي التحديد والتراجع.

يشمل تحويل Markdown العناوين والقوائم والروابط والشيفرة والصور. يعرض مضيف المتصفح تمثيلًا نصيًا. يتوفّر التحرير المرئي في المحرّر الأصلي.

## البدء السريع

macOS أو Windows · من جذور المستودع

```sh
cargo run --locked --offline -p ffcrate-gallery
```

فتح النص الغني للتشكيل و Markdown للاستيراد والتصدير.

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

## Usage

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

### الوثيقة و Markdown

- [`RichDocument`](/api/rust/ffcrate/struct.RichDocument.html) A sequence of formatted fragments and inline elements.
- [`RichDocument::from_markdown`](/api/rust/ffcrate/struct.RichDocument.html#method.from_markdown) Creates a document from supported Markdown.
- [`RichDocument::to_markdown`](/api/rust/ffcrate/struct.RichDocument.html#method.to_markdown) Converts the document back to Markdown.
- [`TextStyle`](/api/rust/ffcrate/struct.TextStyle.html) شكل و لون و حجم الشظية

### التحرير والاستثمار

- [`RichCommand`](/api/rust/ffcrate/enum.RichCommand.html) Operations on allocation, formatting and history.
- [`InlineImage`](/api/rust/ffcrate/struct.InlineImage.html) - Built-in image with size, cropping and fit.
- [`ImageCrop`](/api/rust/ffcrate/struct.ImageCrop.html) - Rectangle trimming in the lobes of the original image.

## القيود

- يُنشر المضيف السيماتيكي DOM عرض نصي، ويستخدم التحرير المسبق Canvas، ويحتوي التصميم الإداري والويجيتات المدمجة على قيود عند تصديرها في Markdown.
