# AppKit — FFCrate

SDK · Нужен адаптер

## Соответствия API

| В исходном проекте | В FFCrate |
| --- | --- |
| `NSWindow, NSWindowController, NSMenu` | `WindowSpec, TitleBar, ContextMenu` |
| `target/action, becomeFirstResponder` | событие Action, ElementRef |

## Как перенести

Табуляцию, NSWindow и меню сначала сохраните в хосте. Экран переопишите Node. Responder chain и системные команды перенесите в Application/WindowCommand после проверки.

### Окно, toolbar и меню

Разложите AppKit chrome и содержимое. Проверьте native меню, модель активации и мультиоконность.

`desktop.rs`

```rust
use ffcrate::{GlobalId, Node, WindowSpec, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let presented = use_state(|| false);
    let toggle = on_press(|e| presented.update(e, |value| !value));
    let spec = WindowSpec::new("Project inspector", "inspector", 520, 370).custom_chrome(true);

    let window = if *presented.get() {
        view! {
            <Dialog id={GlobalId::new(36)} title={spec.title} on_dismiss={toggle}>
                <Text text={format!("{} × {} · /{}", spec.width, spec.height, spec.route)}/>
            </Dialog>
        }
    } else {
        view! { <Spacer/> }
    };
    view! {
        <Column gap={9.0}>
            <Text text="Secondary window route: inspector" wrap={true}/>
            <Button key={toggle} action={toggle} label="Show window"/>
            {window}
        </Column>
    }
}
```

**Что проверить**

Переместите фокус между окнами и вызовите команду из контекстного меню.

[Документация к примеру](/ru/libraries/desktop/)

### Responder chain и first responder

Свяжите scoping действий с окном. Фокус делегируйте хосту по ключу узла.

`use_element_ref.rs`

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn form(cx: &mut Scope<'_>) -> Node {
    let field = use_element_ref();
    let focus = on_press(|event| {
        field.focus(event.commands);
        field.select_all(event.commands);
    });
    view! {
        <View class="gap-2">
            <Input reference={field} placeholder="Order code" />
            <Button action={focus} label="Select code" />
        </View>
    }
}
```

**Что проверить**

После закрытия дочернего окна фокус возвращается в родительское.

[Документация к примеру](/ru/libraries/hooks/#api)

## Проверка результата

Проверьте Cmd shortcuts, drag types, несколько экранов с DPI и закрытие окна с активным системным диалогом.

## Что поддерживается в FFCrate

Сторонние NSView, document workflow и AppKit bindings требуют обвязки.

[Документация FFCrate](/ru/libraries/desktop/) · [Первоисточник](https://developer.apple.com/documentation/appkit)
