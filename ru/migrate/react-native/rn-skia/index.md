# React Native Skia — FFCrate

Библиотека · Частичное покрытие

8 799 звёзд GitHub на 2026-12-04. [Источник показателя](https://github.com/wcandillon/react-native-skia)

## Соответствия API

| В исходном проекте | В FFCrate |
| --- | --- |
| `Canvas, Path, Group, Image` | `Vector/Canvas, Node::image` |
| `RuntimeEffect, Skia shader, backdrop` | команды рендера, BackdropBlur, GPU-адаптер |

## Как перенести

Разложите Canvas на Path, изображения, текст, клип и композитинг. Простую геометрию переведите в Vector/Canvas, шейдеры проверьте в ffcrate-graphics и конкретном бэкенде.

### Геометрия, текст и холст

Разберите картинку на простую геометрию, изображения и текст. Векторные иконки можно поставить как Vector или типизированный шрифт.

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

Сравните изображение при другом DPI и масштабе шрифта.

[Документация к примеру](/ru/components/icon/)

### Клиппинг, фильтры и шейдеры

Для встроенного blur проверьте границы и стоимость перерисовки. Runtime shader перенесите на поддерживаемый backend либо оставьте за GPU-адаптером.

`backdrop_blur.rs`

```rust
use ffcrate::{Align, Color, ImageFit, Node, component, hooks::Scope, view};

#[component]
fn backdrop_blur(cx: &mut Scope<'_>) -> Node {
    let blur = use_state(|| true);
    let toggle = on_press(|e| blur.update(e, |value| !value));
    view! {
        <Stack height={150.0}>
            <Image src="/assets/preview/press.png" fit={ImageFit::Cover}/>
            <Column align={Align::Center} padding={20.0}>
                <Column padding={10.0} radius={8.0} backdrop_blur={if *blur.get() { 12.0 } else { 0.0 }}
                        background={Color::rgba(49, 70, 93, 100)}>
                    <Button key={toggle} action={toggle} label="The background effect"/>
                </Column>
            </Column>
        </Stack>
    }
}
```

**Что проверить**

Снимите кадр со скроллом и сравните границы эффекта.

[Документация к примеру](/ru/components/backdrop-blur/)

## Проверка результата

Проверьте эталоны на разных DPI, цветовой профиль, масштаб текста и бюджет кадра.

## Что поддерживается в FFCrate

Полный API Skia, SVG-эффекты и кроссплатформенные runtime shaders не предоставляются.

[Документация FFCrate](/ru/api/#ffcrate-graphics) · [Первоисточник](https://github.com/Shopify/react-native-skia)
