# React Native Render HTML - FFCrate

Библиотека · Частичное покрытие

3 653 звёзд GitHub на 2026-12-04. [Источник показателя](https://github.com/meliorence/react-native-render-html)

## Соответствия API

| В исходном проекте | В FFCrate |
| --- | --- |
| `RenderHTML, source, tagsStyles` | ffcrate-html и политика ссылок |
| `custom HTMLElementModel, renderers, images` | узлы RichDocument, Image и адаптер |

## Как перенести

Разделите источники HTML, разрешённые атрибуты, ссылки и пользовательские рендереры. Перенесите поддерживаемый HTML через ffcrate-html. Для сложной страницы используйте WebView или явные Node.

### HTML и безопасные ссылки

Выделите подмножество разметки и адаптер для внешних ссылок. Стили HTML приводите к поддерживаемому виду с учётом хоста.

`rich_editor.rs`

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

**Что проверить**

Проверьте заголовок, список и обработку неизвестного элемента.

[Документация к примеру](/ru/components/rich-editor/)

### Встроенные изображения и custom renderers

Выделите ресурс картинки из разметки и настройте размер и fit. Для custom renderer опишите семантику и fallback.

`image.rs`

```rust
use ffcrate::{ImageFit, Node, component, hooks::Scope, view};

#[component]
fn image(cx: &mut Scope<'_>) -> Node {
    let cover = use_state(|| false);
    let fit = on_press(|e| cover.update(e, |value| !value));
    let (mode, label) = if *cover.get() {
        (ImageFit::Cover, "to register")
    } else {
        (ImageFit::Contain, "fill in")
    };
    view! {
        <Column gap={8.0}>
            <Image src="/assets/preview/press.png" accessible_name="Illustration of the print" height={122.0} fit={mode}/>
            <Button key={fit} action={fit} label={label}/>
        </Column>
    }
}
```

**Что проверить**

Проверьте недоступный ресурс и длинный текст вокруг изображения.

[Документация к примеру](/ru/components/image/)

## Проверка результата

Проверьте длинный текст, списки, обработку ссылок, неожиданные атрибуты и RTL.

## Что поддерживается в FFCrate

Модель CSS браузера и регистрация custom renderers React Native не воссоздаются автоматически.

[Документация FFCrate](/ru/api/#ffcrate-html) · [Первоисточник](https://meliorence.github.io/react-native-render-html/)
