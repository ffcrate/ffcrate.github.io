# Markdown

Преобразуйте поддерживаемые блоки и форматирование Markdown в RichDocument и обратно.

Платформы — Преобразование на всех платформах. Пример редактора в Canvas/Wasm.

[Storybook Контроль](/playground/components/markdown/) · [Встроенный пример](/playground/embed/components/markdown/)

## JSX

```rust
use ffcrate::{Node, RichDocument, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>, source: &str) -> Node {
    let document = use_memo(source.to_owned(), || RichDocument::from_markdown(source));
    view! { <Text document={(*document).clone()} wrap={true}/> }
}
```

## Пример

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

## Методы

- `from_markdown` (`&str → RichDocument`) — Читает поддерживаемые элементы Markdown.
- `to_markdown` (`&self → String`) — Сохраняет переносимое текстовое представление.

### Импорт и экспорт

Используйте Markdown для заголовков, списков, ссылок, выделения и ссылок на изображения. В примере исходный текст меняет документ в нижнем поле.

### Хранение документа

Храните исходный RichDocument для сохранения цветов, размеров шрифта, вложенных виджетов и обрезки изображений. Экспорт Markdown даёт переносимое текстовое представление.

[Rust API](/api/rust/ffcrate/struct.RichDocument.html#method.from_markdown)
