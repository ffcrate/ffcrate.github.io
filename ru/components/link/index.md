# Link

Откройте страницу или ресурс элементом с семантикой HTML-ссылки.

Платформы — macOS, Windows и веб.

[Storybook Контроль](/playground/components/link/) · [Встроенный пример](/playground/embed/components/link/)

## JSX

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn example(_cx: &mut Scope<'_>, url: &str) -> Node {
    view! { <Link href={url}><Text text="Open the catalogue"/></Link> }
}
```

## Пример

```rust
use ffcrate::{Align, BuiltinIcon, ColorRole, IconSize, Node, WindowCommand, component, hooks::Scope, view};

#[component]
fn link(cx: &mut Scope<'_>) -> Node {
    let open = on_press(|e| {
        e.commands
            .push(WindowCommand::OpenBrowser("/guides/start/".into()))
    });
    view! {
        <Column align={Align::Center}>
            <Link key={open} action={open} href="/guides/start/">
                <Row align={Align::Center} gap={4.0}>
                    <Text text="The launch guide" color_role={ColorRole::Accent}/>
                    {BuiltinIcon::ExternalLink.render(IconSize::Xs).color_role(ColorRole::Accent)}
                </Row>
            </Link>
        </Column>
    }
}
```

## Методы

- `href` (`impl Into<String>`) — Относительный путь либо абсолютный HTTP(S)-адрес.
- `text / accessible_name` (`impl Into<String>`) — Назначение ссылки в обычном тексте или доступном имени.

### Адрес назначения

Выбирайте ссылку для перехода к документу или странице. Используйте текст, из которого понятен адресат перехода. Для команды на текущем экране подойдёт Button.

### Маршрутизация

Семантический веб-рендерер выводит ссылку с `href`. Хост Storybook перехватывает обычные переходы по своим маршрутам, а внешние адреса оставляет браузеру.

[Rust API](/api/rust/ffcrate/struct.Node.html#method.link)
