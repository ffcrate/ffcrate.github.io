# محرر RichDocument

حرّر نصًا منسقًا وعناصر مضمّنة في حقل نصي أصلي.

والمنابر هي macOS و Windows و Canvas/ Wasm.

[Storybook Controls](/playground/components/rich-editor/) · [مثال على البناء](/playground/embed/components/rich-editor/)

## JSX

```rust
use ffcrate::{Node, RichDocument, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>, document: RichDocument) -> Node {
    let editor = cx.action("editor");
    view! { <TextArea key={editor} document={document} height={132.0}/> }
}
```

## مثال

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

## الطرائق

- `span` (`(text, TextStyle)`) - Fragment with color, size and formatting.
- `image / widget` (`InlineImage / (Node, Size and text)`) - صورة أو عقد تعسفي في حدود خط.
- `Node::document` (`RichDocument`) - Attaches a document to an input field or text node.

### Text و Inline Objects

إرسال إلى المحرر وثيقة مع أجزاء عادية وتشكيلية `InlineImage` يحفظ حجمها ووضع الشكل ومساحة القطع `widget` يضع العقد ويصف حجمها وتوقيعها.

### التخزين والتخزين

حفظ الصورة `RichChange` جنبا إلى جنب مع بيانات التقرير. يتم تطبيق الأوامر `RichCommand` على النسخة وتعديل المستند. يتم النظر في حركات النسخة في بايت UTF-8 من النص المنطقي.

[Rust API](/api/rust/ffcrate/struct.RichDocument.html)
