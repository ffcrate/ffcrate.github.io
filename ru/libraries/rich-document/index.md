# Документы и Markdown

Редактируйте форматированный текст и изображения в строке в нативных полях. Импортируйте и экспортируйте поддерживаемую разметку Markdown.

Платформы — macOS · Windows.

`RichDocument` хранит форматирование, изображения и встроенные объекты. Нативный редактор поддерживает выделение и отмену.

Преобразование Markdown охватывает заголовки, списки, ссылки, код и изображения. Браузер выводит текстовое представление. Визуальное редактирование доступно в нативном редакторе.

## Быстрый старт

macOS или Windows · из корня репозитория

```sh
cargo run --locked --offline -p ffcrate-gallery
```

Откройте Rich text для редактирования форматирования и Markdown для импорта и экспорта.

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

## использование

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

### Документ и Markdown

- [`RichDocument`](/api/rust/ffcrate/struct.RichDocument.html) — Последовательность форматированных фрагментов и inline-элементов.
- [`RichDocument::from_markdown`](/api/rust/ffcrate/struct.RichDocument.html#method.from_markdown) — Создаёт документ из поддерживаемого Markdown.
- [`RichDocument::to_markdown`](/api/rust/ffcrate/struct.RichDocument.html#method.to_markdown) — Преобразует документ обратно в Markdown.
- [`TextStyle`](/api/rust/ffcrate/struct.TextStyle.html) — Начертание, цвет и размер фрагмента.

### Редактирование и вложения

- [`RichCommand`](/api/rust/ffcrate/enum.RichCommand.html) — Операции над выделением, форматированием и историей.
- [`InlineImage`](/api/rust/ffcrate/struct.InlineImage.html) — Встроенное изображение с размером, обрезкой и fit.
- [`ImageCrop`](/api/rust/ffcrate/struct.ImageCrop.html) — Прямоугольник обрезки в долях исходного изображения.

## Ограничения

- Семантический DOM-хост публикует текстовую проекцию. Превью редактирования использует Canvas. Произвольное оформление и встроенные виджеты имеют ограничения при экспорте в Markdown.
