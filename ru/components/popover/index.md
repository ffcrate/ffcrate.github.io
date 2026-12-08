# Popover

Покажите панель с заголовком и интерактивным содержимым рядом с привязанным элементом.

Платформы — macOS, Windows и веб.

[Storybook Контроль](/playground/components/popover/) · [Встроенный пример](/playground/embed/components/popover/)

## JSX

```rust
use ffcrate::{GlobalId, Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>, anchor: u64, content: Node) -> Node {
    let id = GlobalId::new(cx.action("summary"));
    view! { <Popover id={id} anchor={anchor} label="Project summary">{content}</Popover> }
}
```

## Пример

```rust
use ffcrate::{GlobalId, Node, component, hooks::Scope, view};

#[component]
fn popover(cx: &mut Scope<'_>) -> Node {
    let open = use_state(|| false);
    let trigger = on_press(|e| open.update(e, |value| !value));
    let dismiss = on_press(|e| open.set(e, false));
    let layer = (*open.get()).then(|| {
        view! {
            <Popover id={GlobalId::new(29)} anchor={trigger} label="Project Atlas" on_dismiss={dismiss}>
                <Text text="87 items completed"/>
            </Popover>
        }
    });
    view! {
        <View class="items-center">
            <Button key={trigger} action={trigger} label="Project details" />
            {layer}
        </View>
    }
}
```

## Методы

- `new` (`(GlobalId, key, name and other words Node`) — Самостоятельный слой, якорь, имя и содержимое.
- `placement` (`Placement`) — Сторона относительно якоря.
- `on_dismiss` (`u64`) — Запрос закрытия панели.

### Детали рядом с записью

Покажите краткое резюме или связанные с ним действия рядом с кнопкой. Дайте панели название и компактный контент.

### Состояние слоя

Храните состояние открытия в сцене и удаляйте Popover по действию `on_dismiss`. Для подтверждения, которое требует ответа перед возвратом к фону, используйте Dialog.

[Rust API](/api/rust/ffcrate/struct.Popover.html)
