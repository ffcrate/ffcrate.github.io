# Оформление

Используйте цветовые роли, которые меняются вместе с темой, и классы для отступов, раскладки и состояний.

Платформы — macOS · Windows · Web.

Задайте семантическую роль для цвета, который должен меняться вместе с темой. Для ряда данных, который должен выглядеть одинаково в обеих темах, выберите фиксированный оттенок.

Классы задают цвета, отступы, раскладку и состояния интерфейса. Из Rust через свойства можно передать измерения и значения из модели.

## Быстрый старт

macOS или Windows · из корня репозитория

```sh
cargo run --locked --offline -p ffcrate-gallery
```

В Semantic tokens сравните каждую роль в светлой и тёмной теме. Colors показывает фиксированные шкалы.

## JSX

```rust
use ffcrate::{ColorRole, Node, Theme, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let dark = use_state(|| false);
    let toggle = on_press(|e| dark.update(e, |value| !value));
    let theme = if *dark.get() {
        Theme::Dark
    } else {
        Theme::Light
    };

    view! {
        <Column theme={theme} padding={15.0} gap={9.0} radius={10.0}
                background_role={ColorRole::Surface}>
            <Text text="Project ready" color_role={ColorRole::Positive}/>
            <Button key={toggle} action={toggle} label="Switch panel theme"/>
        </Column>
    }
}
```

## использование

```rust
use ffcrate::{Node, Theme, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let dark = use_state(|| false);
    let toggle = on_press(|e| dark.update(e, |value| !value));
    let theme = if *dark.get() {
        Theme::Dark
    } else {
        Theme::Light
    };

    view! {
        <Column theme={theme} class="p-3 gap-2 bg-accent rounded-lg">
            <Text class="text-on-accent" text="Accent color role"/>
            <Button key={toggle} action={toggle} label="Light / dark"/>
        </Column>
    }
}
```

## Rust API

### Цвет и тема

- [`Theme`](/api/rust/ffcrate/enum.Theme.html) — Светлая и тёмная схема.
- [`ColorRole::resolve`](/api/rust/ffcrate/enum.ColorRole.html#method.resolve) — Выбирает цвет семантической роли в заданной теме.
- [`Hue`](/api/rust/ffcrate/enum.Hue.html) — Фиксированные шкалы для графиков и визуализации.

### Классы и стили

- [`classes!`](/api/rust/ffcrate/macro.classes.html) — Проверка утилит на этапе сборки.
- [`StyleRule`](/api/rust/ffcrate/struct.StyleRule.html) — Значение свойства с условием применения.
- [`Node::theme`](/api/rust/ffcrate/struct.Node.html#method.theme) — Назначает тему поддереву.

## Ограничения

- Для статуса интерфейса используйте ColorRole. Для фиксированной шкалы данных берите оттенок из Hue.
