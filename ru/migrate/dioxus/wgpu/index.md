# wgpu → FFCrate

Библиотека · Нужен адаптер

18 702 звёзд GitHub на 2026-12-04. [Источник показателя](https://github.com/gfx-rs/wgpu)

## Соответствия API

| В исходном проекте | В FFCrate |
| --- | --- |
| `Adapter, Surface, Device, Queue` | изолированный GPU-адаптер |
| `RenderPass, shaders, textures` | Vector/Canvas, Image, нативный backend |

## Как перенести

Отделите интерфейс от render pass, device limits, WGSL и цветов. Перенесите простой Canvas, сложный GPU рендерер оставьте собственной поверхностью в принимающем приложении.

### Устройство, encoder и поверхность

Сохраните управление GPU на его хосте. Сцена передаёт команды и данные, а модель не хранит Surface.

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

Воспроизведите resize, device lost и изменение формата swapchain.

### Текстуры и простые эффекты

Вычислите, что можно выразить встроенной графикой. Шейдеры с произвольным pipeline оставьте специализированному модулю.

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

Сравните alpha, цветовой профиль и время кадра.

[Документация к примеру](/ru/components/backdrop-blur/)

## Проверка результата

Проверьте потерю контекста, пересоздание поверхности, DPR, альфу и графические эталоны на целевом GPU.

## Что поддерживается в FFCrate

Ни WGSL-интерфейс, ни бэкенд WebGPU не входят в FFCrate.

[Документация FFCrate](/ru/api/#ffcrate-graphics) · [Первоисточник](https://wgpu.rs/)
