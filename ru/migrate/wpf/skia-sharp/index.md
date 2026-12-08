# SkiaSharp — FFCrate

Библиотека · Нужен адаптер

5 654 звёзд GitHub на 2026-12-04. [Источник показателя](https://github.com/mono/SkiaSharp)

## Соответствия API

| В исходном проекте | В FFCrate |
| --- | --- |
| `SKCanvas, SKPath, SKPaint` | Vector, Node, встроенная графика |
| `SKSurface, shaders, ClipPath` | Canvas или отдельный GPU-адаптер |

## Как перенести

Преобразуйте команды SKCanvas по примитивам, заложите подготовку ресурсов и пиксельные эталоны. Сложные эффекты и GPU шейдеры разместите за отдельно проверенной поверхностью.

### SKCanvas, paint и текст

Отделите статический путь, цвет и текст. Векторную геометрию переведите по частям, сохранив систему координат.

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

Сравните внешний контур на двух DPI.

[Документация к примеру](/ru/components/icon/)

### Surface, фильтры и клип

Для сложного клиппинга и фильтров опишите минимум возможностей. Используйте встроенное размытие в сценарии, который ему соответствует.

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

Проверьте прозрачность и обрезку на границе слоя.

[Документация к примеру](/ru/components/backdrop-blur/)

## Проверка результата

Проверьте blur/clipping, текстовые метрики, P3/sRGB, экспорт и память.

## Что поддерживается в FFCrate

Растеризатор и эффекты SkiaSharp не переиспользуются в Canvas FFCrate.

[Документация FFCrate](/ru/api/#ffcrate-graphics) · [Первоисточник](https://learn.microsoft.com/en-us/dotnet/api/skiasharp)
