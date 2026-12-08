# Превью устройств

Проверяйте раскладку, ввод и безопасные области в браузерном превью с профилями macOS, Windows, iOS и Android.

Platforms — Web · профили macOS, Windows, iOS и Android.

Превью запускает сцену в Wasm и рисует её на Canvas. Выбранный профиль задаёт размеры области и безопасные отступы.

В браузере проверьте кнопки, прокрутку, ввод и жесты. Системные сервисы и нативную отрисовку проверьте на целевом устройстве.

## Быстрый старт

Rust wasm32-unknown-unknown · из корня репозитория

```sh
./scripts/build-docs.sh
```

Откройте /preview/ на сервере документации. Выберите сцену, профиль и ориентацию. Область сцены пересчитывается по выбранному устройству.

## JSX

```rust
use ffcrate::{Node, component, hooks::Scope, view};
use ffcrate_preview::{Device, Orientation};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let landscape = use_state(|| false);
    let rotate = on_press(|e| landscape.update(e, |value| !value));
    let orientation = if *landscape.get() {
        Orientation::Landscape
    } else {
        Orientation::Portrait
    };
    let viewport = Device::Ios.viewport(orientation);
    let work = viewport.content();
    let size = format!("iOS: {} × {} px", viewport.size.width, viewport.size.height);
    let area = format!("Content area: {} × {} px", work.width, work.height);

    view! {
        <Column gap={8.0}>
            <Text text={size} bold={true}/>
            <Text text={area}/>
            <Button key={rotate} action={rotate} label="Change orientation"/>
        </Column>
    }
}
```

## использование

```rust
use ffcrate::{Node, component, hooks::Scope, view};
use ffcrate_preview::{Device, Orientation};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let landscape = use_state(|| false);
    let rotate = on_press(|e| landscape.update(e, |value| !value));
    let orientation = if *landscape.get() {
        Orientation::Landscape
    } else {
        Orientation::Portrait
    };
    let viewport = Device::Ios.viewport(orientation);
    let work = viewport.content();
    let size = format!("iOS: {} × {} px", viewport.size.width, viewport.size.height);
    let area = format!("Content area: {} × {} px", work.width, work.height);

    view! { <Button key={rotate} action={rotate} label={area}/> }
}
```

## Rust API

### Профили

- [`Device`](/api/rust/ffcrate_preview/enum.Device.html) — Профили платформ и свободная область Canvas.
- [`Orientation`](/api/rust/ffcrate_preview/enum.Orientation.html) — Портретное и альбомное размещение.
- [`Viewport::content`](/api/rust/ffcrate_preview/struct.Viewport.html#method.content) — Вычисляет рабочую область с учётом safe area.

### Хост и события

- [`Preview::paint`](/api/rust/ffcrate_preview/struct.Preview.html#method.paint) — Отрисовка и применение эффектов после монтажа.
- [`Preview::dispatch`](/api/rust/ffcrate_preview/struct.Preview.html#method.dispatch) — Передача пользовательского и платформенного события.
- [`Preview::configure`](/api/rust/ffcrate_preview/struct.Preview.html#method.configure) — Обновление профиля, темы и предпочтений движения.

## Ограничения

- Canvas рисует дерево FFCrate в геометрии выбранного профиля. Системные диалоги, поведение аппаратных сенсоров и точность системных шрифтов проверяются в целевой ОС.
