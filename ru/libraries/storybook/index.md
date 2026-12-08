# Storybook

Открывайте общие сцены в нативных окнах и браузере, меняйте параметры и запускайте примеры на JSX.

Платформы — macOS · Windows · Web.

`ffcrate-gallery-scene` содержит общие примеры. `ffcrate-gallery` открывает их на компьютере, а `ffcrate-web-storybook` экспортирует в HTML и Wasm.

Нативный отладочный хост может перезагрузить модуль сцены из `ffcrate-gallery-live-scene`. Документация встраивает браузерные примеры.

## Быстрый старт

macOS или Windows · из корня репозитория

```sh
cargo run --locked --offline -p ffcrate-gallery
```

В левом меню выберите компонент, библиотеку, экран или сценарий. Общие истории доступны в браузере и нативном каталоге.

## JSX

```rust
use ffcrate::{Node, component, hooks::Scope, view};
use ffcrate_gallery_scene::catalog::{Availability, Platform, Story};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let web = use_state(|| true);
    let switch = on_press(|e| web.update(e, |value| !value));
    let host = if *web.get() {
        Platform::Web
    } else {
        Platform::Desktop
    };
    let status = Story::new(
        90,
        "Project",
        "Project",
        "Project status",
        Availability::Shared,
        |_| Vec::new(),
    );
    let windows = Story::new(
        91,
        "Windows",
        "Windows",
        "Window controls",
        Availability::Native,
        |_| Vec::new(),
    );
    let entries = [status, windows]
        .into_iter()
        .filter(|story| story.available(host));
    let label = if *web.get() {
        "Host: Web"
    } else {
        "Host: Desktop"
    };

    let rows: Vec<_> = entries.map(|story| view! { <Text text={story.title} /> }).collect();
    view! {
        <View class="gap-2">
            <Text class="font-bold" text="Stories for the selected host" />
            <View class="gap-2">{rows}</View>
            <Button key={switch} action={switch} label={label}/>
        </View>
    }
}
```

## использование

```rust
use ffcrate::{Node, component, hooks::Scope, view};
use ffcrate_gallery_scene::catalog::{Availability, Platform, Story};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let web = use_state(|| true);
    let switch = on_press(|e| web.update(e, |value| !value));
    let host = if *web.get() {
        Platform::Web
    } else {
        Platform::Desktop
    };
    let status = Story::new(
        90,
        "Project",
        "Project",
        "Project status",
        Availability::Shared,
        |_| Vec::new(),
    );
    let windows = Story::new(
        91,
        "Windows",
        "Windows",
        "Window controls",
        Availability::Native,
        |_| Vec::new(),
    );
    let entries = [status, windows]
        .into_iter()
        .filter(|story| story.available(host));
    let label = if *web.get() {
        "Host: Web"
    } else {
        "Host: Desktop"
    };

    let rows: Vec<_> = entries.map(|story| view! { <Text text={story.title} /> }).collect();
    view! {
        <View class="gap-2">
            <Button key={switch} action={switch} label={label}/>
            <View class="gap-2">{rows}</View>
        </View>
    }
}
```

## Rust API

### Каталог

- [`Story`](/api/rust/ffcrate_gallery_scene/catalog/struct.Story.html) — Название, описание, платформа и функция построения сцены.
- [`StoryView`](/api/rust/ffcrate_gallery_scene/catalog/struct.StoryView.html) — Модель, параметры страницы и текущий хост.
- [`Availability`](/api/rust/ffcrate_gallery_scene/catalog/enum.Availability.html) — Общая, нативная или браузерная история.
- [`catalog::listed`](/api/rust/ffcrate_gallery_scene/catalog/fn.listed.html) — Истории, доступные в указанном хосте.

### Хосты

- [`Gallery`](/api/rust/ffcrate_gallery_scene/struct.Gallery.html) — Сцена и обработчики нативного каталога.
- [`Storybook`](/api/rust/ffcrate_web_storybook/struct.Storybook.html) — Сцена браузерного каталога.

## Ограничения

- Профили браузера воспроизводят размер и безопасные области устройства. Системные функции проверяйте в нативном хосте целевой платформы.
