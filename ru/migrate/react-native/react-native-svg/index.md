# Реакция-нативный SVG FFCrate

Библиотека · Частичное покрытие

8 020 звёзд GitHub на 2026-12-04. [Источник показателя](https://github.com/software-mansion/react-native-svg)

## Соответствия API

| В исходном проекте | В FFCrate |
| --- | --- |
| `Svg, Path, Circle, viewBox` | Vector/Path или типизированные иконки |
| `Defs, ClipPath, Mask, Animated Svg` | векторный ресурс, Motion или fallback |

## Как перенести

Разберите viewBox, пути, strokes, заливки, clip и gradients. Пиктограммы переводите через Icon Studio, простую анимируемую геометрию в Vector, а статичные сложные рисунки проверяйте как ресурсы.

### Геометрия, теги и размеры

Приведите координаты к целевому view box, цвет задайте семантической ролью. Простые глифы можно собрать в шрифт.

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

Сравните bounds и цвет при двух размерах.

[Документация к примеру](/ru/components/icon/)

### Маски, градиенты и анимация

Динамический transform переносите анимацией узла или траектории. Для масок и фильтров подтвердите возможности рендера, при необходимости оставьте ресурс растровым.

`animation.rs`

```rust
use ffcrate::{Animate, ColorRole, Easing, Node, Transition, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let open = use_state(|| false);
    let toggle = on_press(|e| open.update(e, |value| !value));
    let width = if *open.get() { 210.0 } else { 42.0 };
    let motion = Transition::new(Animate::Width, 260).easing(Easing::EaseInOut);

    view! {
        <Column align={ffcrate::Align::Start} gap={12.0}>
            <Spacer key={31} width={width} height={40.0} radius={8.0}
                    background_role={ColorRole::Accent} transition={motion}/>
            <Button key={toggle} action={toggle} label="Expand / collapse"/>
        </Column>
    }
}
```

**Что проверить**

Сравните маску по краям и поведение после смены темы.

[Документация к примеру](/ru/libraries/animation/)

## Проверка результата

Сравните размеры и fill rule, вложенные трансформации и кадры на двух DPI.

## Что поддерживается в FFCrate

FFCrate не импортирует полный SVG scene graph на каждом нативном хосте.

[Документация FFCrate](/ru/api/#ffcrate-graphics) · [Первоисточник](https://github.com/software-mansion/react-native-svg)
