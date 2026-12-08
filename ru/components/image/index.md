# Image

Впишите изображение в рамку и выберите видимую область.

Платформы — macOS, Windows и веб.

[Storybook Контроль](/playground/components/image/) · [Встроенный пример](/playground/embed/components/image/)

## JSX

```rust
use ffcrate::{ImageFit, Node, component, hooks::Scope, view};

#[component]
fn example(_cx: &mut Scope<'_>, src: &str) -> Node {
    view! { <Image src={src} height={160.0} fit={ImageFit::Contain} accessible_name="Project artwork"/> }
}
```

## Пример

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

## Методы

- `src` (`impl Into<String>`) — Путь к изображению.
- `fit` (`ImageFit`) — Правило подгонки под выделенный размер.
- `width / height` (`f32`) — Границы, в которых рисуется изображение.

### Вписать или заполнить

Сравните `Contain` и `Cover` в интерактивном примере. Первый режим показывает изображение целиком, второй заполняет всю область и при необходимости обрезает края. `Stretch` масштабирует ширину и высоту независимо.

### Ресурсы и альтернативный текст

Передайте путь к ресурсу, который доступен хосту. Для содержательного изображения добавьте `accessible_name`, чтобы DOM получил значение alt. Область видимой части inline-изображения задаётся через `InlineImage::crop`.

[Rust API](/api/rust/ffcrate/struct.Node.html#method.picture)
