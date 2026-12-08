# Dialog

Удерживайте фокус клавиатуры внутри модального окна и возвращайте его на кнопку при закрытии.

Платформы — macOS, Windows и веб.

[Storybook Контроль](/playground/components/dialog/) · [Встроенный пример](/playground/embed/components/dialog/)

## JSX

```rust
use ffcrate::{GlobalId, Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>, shown: bool, confirm: u64) -> Node {
    if shown {
        view! {
            <Dialog id={GlobalId::new(cx.action("finish"))} title="Complete the task?">
                <Button key={confirm} action={confirm} label="Complete."/>
            </Dialog>
        }
    } else {
        view! { <Spacer/> }
    }
}
```

## Пример

```rust
use ffcrate::{GlobalId, Node, component, hooks::Scope, view};

#[component]
fn dialog(cx: &mut Scope<'_>) -> Node {
    let open = use_state(|| false);
    let show = on_press(|e| open.set(e, true));
    let close = on_press(|e| open.set(e, false));
    let layer = (*open.get()).then(|| {
        view! {
            <Dialog id={GlobalId::new(30)} title="Check the report?" on_dismiss={close}>
                <Button key={close} action={close} label="Done"/>
            </Dialog>
        }
    });
    view! {
        <View class="items-center">
            <Button key={show} action={show} label="Check the report" />
            {layer}
        </View>
    }
}
```

## Методы

- `new` (`GlobalId Title and content`) — Центрирует модальную панель и использует заголовок как имя.
- `on_dismiss` (`u64`) — Действие запроса закрытия.
- `dismiss_on_outside` (`bool`) — Разрешает закрывать диалог кликом по фону.

### Подтверждение или короткая форма

Дайте диалогу конкретный заголовок и две понятные команды. Открывайте его из `Scene::update`. Сохранение, отмена и закрытие меняют одно значение состояния в модели.

### Фокус и фон

Открытый диалог удерживает клавиатурный фокус внутри модального слоя. После закрытия фокус возвращается к элементу, который его открыл. Обработайте `on_dismiss`, чтобы закрывался Escape.

[Rust API](/api/rust/ffcrate/struct.Dialog.html)
