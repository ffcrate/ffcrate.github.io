# Редактор RichDocument

Редактируйте форматированный текст и встроенные объекты в нативном поле.

Платформы — macOS, Windows и Canvas/Wasm.

[Storybook Контроль](/playground/components/rich-editor/) · [Встроенный пример](/playground/embed/components/rich-editor/)

## JSX

```rust
use ffcrate::{Node, RichDocument, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>, document: RichDocument) -> Node {
    let editor = cx.action("editor");
    view! { <TextArea key={editor} document={document} height={132.0}/> }
}
```

## Пример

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

## Методы

- `span` (`(text, TextStyle)`) — Фрагмент с цветом, размером и форматированием.
- `image / widget` (`InlineImage / (Node, Size and text)`) — Изображение или произвольный узел внутри строки.
- `Node::document` (`RichDocument`) — Прикрепляет документ к полю ввода или текстовому узлу.

### Текст и inline-объекты

Передавайте в редактор документ с обычными и форматированными фрагментами. `InlineImage` хранит размер, режим подгонки и область обрезки. `widget` вставляет узел и описывает его размер и подпись.

### Правки и сохранение

Храните снимки `RichChange` вместе с данными отчёта. Команды `RichCommand` применяются к выделению и редактируют документ. Смещения выделения считаются в байтах UTF-8 логического текста.

[Rust API](/api/rust/ffcrate/struct.RichDocument.html)
