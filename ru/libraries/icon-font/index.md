# Иконки и Icon Studio

Преобразуйте контуры SVG в шрифт TrueType, сравните глифы с оригиналами и сгенерируйте типизированные имена иконок.

Платформы — macOS · Windows · Web.

CLI собирает шрифт и имена глифов на Rust из контуров SVG. В Icon Studio исходники и глифы можно сравнить в двух прокручиваемых сетках.

Регистрируйте несколько иконочных шрифтов в приложении. Выбирайте размер и цвет при каждом использовании глифа.

## Быстрый старт

Из корня репозитория

```sh
cargo run --locked --offline -p ffcrate-icon-font --bin ffcrate-icon -- \
  --family "Factory Navigation" --enum NavIcon \
  --out target/docs-icons/navigation.ttf --bindings target/docs-icons/navigation.rs \
  --preview-dir target/docs-icons/originals \
  apps/storybook/assets/icon-source/arrow-left.svg \
  apps/storybook/assets/icon-source/arrow-right.svg \
  apps/storybook/assets/icon-source/sidebar.svg
```

В target/docs-icons появятся шрифт, типизированное Rust-объявление и исходные превью.

## JSX

```rust
use ffcrate::{Align, ColorRole, IconSize, Node, component, hooks::Scope, view};
use ffcrate_gallery_scene::ControlIcon;

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let confirmed = use_state(|| false);
    let toggle = on_press(|e| confirmed.update(e, |value| !value));
    let (glyph, color) = if *confirmed.get() {
        (ControlIcon::Checkmark, ColorRole::Positive)
    } else {
        (ControlIcon::Moon, ColorRole::Accent)
    };

    view! {
        <Column align={Align::Center} gap={8.0}>
            <Icon glyph={glyph} icon_size={IconSize::L} color_role={color}/>
            <Button key={toggle} action={toggle} label="Change glyph"/>
        </Column>
    }
}
```

## использование

```rust
use ffcrate::{ColorRole, Node, component, hooks::Scope, view};
use ffcrate_gallery_scene::ControlIcon;

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let confirmed = use_state(|| false);
    let toggle = on_press(|e| confirmed.update(e, |value| !value));
    let (glyph, color) = if *confirmed.get() {
        (ControlIcon::Checkmark, ColorRole::Positive)
    } else {
        (ControlIcon::Moon, ColorRole::Accent)
    };

    view! {
        <Button key={toggle} action={toggle} label="Glyph from TTF"
                leading={<Icon glyph={glyph} color_role={color}/>}/>
    }
}
```

## Rust API

### Компилятор

- [`compile`](/api/rust/ffcrate_icon_font/fn.compile.html) — Строит TTF и Rust-описание из локальных исходников.
- [`Options`](/api/rust/ffcrate_icon_font/struct.Options.html) — Семейство, имя enum и существующий базовый шрифт.
- [`Pack`](/api/rust/ffcrate_icon_font/struct.Pack.html) — Результат компиляции и данные глифов.

### Подключение и рисование

- [`register_font`](/api/rust/ffcrate/desktop/fn.register_font.html) — Подключает свой шрифт в нативном приложении.
- [`IconGlyph`](/api/rust/ffcrate/trait.IconGlyph.html) — Типизированное соответствие символа и семейства.
- [`Node::icon`](/api/rust/ffcrate/struct.Node.html#method.icon) — Рисует глиф с темой и размером.

## Ограничения

- При объединении предоставьте статический TrueType в --base. Цвет исходного SVG сохраняется в оригинале для сравнения, а сгенерированный глиф наследует цвет узла.
