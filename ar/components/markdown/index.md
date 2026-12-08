# Markdown

حوّل كتل Markdown وتنسيق السطر المدعوم من وإلى RichDocument.

منابر - تحول عبر جميع المنصات - مثال لمحرر في كانفاس/Wasm.

[Storybook Controls](/playground/components/markdown/) · [مثال على البناء](/playground/embed/components/markdown/)

## JSX

```rust
use ffcrate::{Node, RichDocument, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>, source: &str) -> Node {
    let document = use_memo(source.to_owned(), || RichDocument::from_markdown(source));
    view! { <Text document={(*document).clone()} wrap={true}/> }
}
```

## مثال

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

## الطرائق

- `from_markdown` (`&str → RichDocument`- أقرأ دعم عناصر التأشيرة.
- `to_markdown` (`&self → String`) - Preserves portable textual representation.

### الواردات والتصدير

استخدم Markdown للقبول والقوائم والروابط والمسؤوليات والصور.في المثال، يتغير نص المصدر المستند في الحقل السفلي.

### تخزين الوثيقة

احفظ RichDocument الأصلي للحفاظ على الألوان وأحجام الخط أو الويجيتات المدمجة أو زراعة الصور.

[Rust API](/api/rust/ffcrate/struct.RichDocument.html#method.from_markdown)
