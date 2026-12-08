# Металлический FFCrate

API и стандарты · Нужен адаптер

## Соответствия API

| В исходном проекте | В FFCrate |
| --- | --- |
| `MTLDevice, CAMetalLayer, MTLTexture` | рендер-ресурсы и отдельный GPU-хост |
| `MTLRenderPipelineState, Metal shader` | Vector/композитинг или GPU-адаптер |

## Как перенести

Разделите ресурсы, render passes, шейдеры и синхронизацию. Базовые применения переведите в Vector/GlView, собственный Metal pipeline сохраните как платформенную поверхность.

### Устройство, поверхности и текстуры

Сохраните нативный владелец Surface, если сцена требует Metal-команд. Передавайте понятные команды и размеры, а освобождение ресурсов увяжите с хостом.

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

Проверьте потерю поверхности и смену размеров без утечки.

### Фильтры и визуальная совместимость

Для размытия попробуйте встроенный эффект, для собственных шейдеров зафиксируйте входы и оставьте backend.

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

Сравните прозрачность и масштаб на обычном и Retina дисплее.

[Документация к примеру](/ru/components/backdrop-blur/)

## Проверка результата

Сверьте кадр, формат цвета, порядок освобождения ресурсов и переключение между foreground/background.

## Что поддерживается в FFCrate

Нет общего конвертера Metal shaders или стабильного полного GPU API для всех хостов.

[Документация FFCrate](/ru/api/#ffcrate-graphics) · [Первоисточник](https://developer.apple.com/documentation/metal)
