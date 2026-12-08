# Skeleton

Зарезервируйте место под содержимое, пока оно загружается.

Платформы — macOS, Windows и веб.

[Storybook Контроль](/playground/components/skeleton/) · [Встроенный пример](/playground/embed/components/skeleton/)

## JSX

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn example(_cx: &mut Scope<'_>, loading: bool) -> Node {
    if loading {
        view! { <Skeleton width={150.0} height={18.0}/> }
    } else {
        view! { <Text text="Data uploaded"/> }
    }
}
```

## Пример

```rust
use ffcrate::{Align, Node, component, hooks::Scope, view};

#[component]
fn skeleton(cx: &mut Scope<'_>) -> Node {
    let loading = use_state(|| true);
    let toggle = on_press(|e| loading.update(e, |value| !value));
    let (content, label) = if *loading.get() {
        (
            view! {
                <Column align={Align::Start} gap={8.0}>
                    <Skeleton width={139.0}/>
                    <Skeleton width={98.0}/>
                </Column>
            },
            "Finish the charging",
        )
    } else {
        (view! { <Text text="The summary is ready"/> }, "Load again")
    };
    view! {
        <Column align={Align::Center} gap={12.0}>
            {content}
            <Button key={toggle} action={toggle} label={label}/>
        </Column>
    }
}
```

## Методы

- `height / width` (`f32`) — Размер заглушки под будущий элемент.
- `radius` (`f32`) — Скругление. Для круглой заглушки задайте равные ширину и высоту.

### Сохранение размера

Разложите заглушки в тех же местах, где появится заголовок, текст и изображение. В примере отключите загрузку и проверьте, как заглушки сменяются содержимым.

### Анимация и семантика

Нативная и веб-отрисовка учитывают предпочтение уменьшенного движения. Состояние загрузки можно объявить текстом рядом с областью. Сама заглушка скрыта от дерева доступности DOM.

[Rust API](/api/rust/ffcrate/struct.Node.html#method.skeleton)
