# встроенная графика FFCrate

Библиотека · Нужен адаптер

1 355 звёзд GitHub на 2026-12-04. [Источник показателя](https://github.com/embedded-graphics/embedded-graphics)

## Соответствия API

| В исходном проекте | В FFCrate |
| --- | --- |
| `DrawTarget, PrimitiveStyle, PixelColor` | Vector/Canvas, аппаратный backend |
| `Display, OriginDimensions, framebuffer` | граница дисплея и ввода |

## Как перенести

Выделите драйвер дисплея и преобразуйте операции рисования в реализацию Canvas. Начните с небольшого экрана со стабильными ключами и настройте ввод, размер кадра и память.

### Примитивы, координаты и цвет

Сохраните разрешение, геометрию и битовый формат. Простейшие иконки можно выразить общими средствами; совместимость вывода проверьте на дисплее.

`icon.rs`

```rust
use crate::ControlIcon;
use ffcrate::{Align, ColorRole, IconSize, Node, hooks::Scope, view};

fn icon(_cx: &mut Scope<'_>) -> Node {
    view! {
        <Row align={Align::Center} gap={8.0}>
            <Icon glyph={ControlIcon::Checkmark} icon_size={IconSize::L} color_role={ColorRole::Positive}/>
            <Text text="Project ready"/>
        </Row>
    }
}
```

**Что проверить**

Сравните края фигуры и альфу на целевой палитре.

[Документация к примеру](/ru/components/icon/)

### Кадр, память и адаптер устройства

Определите формат кадра и порядок вызовов драйвера. Интерактивность одного пилотного экрана испытаете прежде, чем менять остальной UI.

`host_command.rs`

```rust
enum Command {
    OpenOrder(u64),
    Cancel,
}

fn decode(name: &str, payload: &str) -> Option<Command> {
    match name {
        "open-order" => Some(Command::OpenOrder(payload.parse().ok()?)),
        "cancel" if payload.is_empty() => Some(Command::Cancel),
        _ => None,
    }
}
```

**Что проверить**

Проверьте ограничение памяти и ввод без оконного хоста.

## Проверка результата

Измерьте RAM, бюджет кадра и время отклика ввода на конкретной плате.

## Что поддерживается в FFCrate

Плата и framebuffer требуют собственного хоста.

[Документация FFCrate](/ru/libraries/core/) · [Первоисточник](https://docs.rs/embedded-graphics/latest/embedded_graphics/)
