# Stack

Наложите элементы друг на друга, например подпись на изображение.

Платформы — macOS, Windows и веб.

[Storybook Контроль](/playground/components/stack/) · [Встроенный пример](/playground/embed/components/stack/)

## JSX

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn example(_cx: &mut Scope<'_>, artwork: Node, label: Node) -> Node {
    view! {
        <Stack height={168.0}>
            {artwork}
            {label}
        </Stack>
    }
}
```

## Пример

```rust
use ffcrate::{Align, ColorRole, ImageFit, Node, hooks::Scope, view};

fn stack(_cx: &mut Scope<'_>) -> Node {
    view! {
        <Stack height={140.0}>
            <Image src="/assets/preview/press.png" fit={ImageFit::Cover}/>
            <Column padding={12.0} align={Align::Start}>
                <Text text="Project Atlas" padding={8.0} radius={8.0} background_role={ColorRole::Surface}/>
            </Column>
        </Stack>
    }
}
```

## Методы

- `child / children` (`Node / collection Node`) — Добавляет слои от нижнего к верхнему.
- `width / height` (`f32`) — Доступная область наложения в логических пикселях.

### Порядок рисования

Поместите изображение первым, а информационную панель вторым дочерним узлом. Более поздний узел рисуется поверх раннего.

### Локальное наложение

Размер Stack можно задать через `width` и `height`. Для слоя, который должен закрепиться у кнопки поверх всей сцены, используйте Popup.

[Rust API](/api/rust/ffcrate/struct.Node.html#method.stack)
