# MenuBarExtra

Откройте панель приложения из строки меню macOS или области уведомлений Windows.

Платформы — macOS и Windows.

[Storybook Контроль](/playground/components/menu-bar-extra/) · [Встроенный пример](/playground/embed/components/menu-bar-extra/)

## JSX

```rust
use ffcrate::{Node, WindowSpec, component, desktop::Application, desktop::MenuBarExtra, hooks::ComponentScene, hooks::Scope, view};

#[component]
fn status(_cx: &mut Scope<'_>) -> Node {
    view! { <Text text="Project Atlas is active"/> }
}

fn run() -> Result<(), String> {
    let panel = WindowSpec::new("state", "status", 230, 100);
    Application::new(ComponentScene::new(49, status))
        .menu_bar_extra(MenuBarExtra::new("Line status", panel))
        .run(WindowSpec::new("Activity", "main", 480, 320))
}
```

## Пример

```rust
use super::{example_parameter, store_key};
use ffcrate::{Align, ButtonVariant, ColorRole, GlobalId, Node, component, hooks::Scope, view};

#[component]
fn menu_bar_extra(cx: &mut Scope<'_>) -> Node {
    let open = knob(cx, "menu-bar-extra", "status-open") == "on";
    let toggle = on_press(|e| {
        let open =
            example_parameter(e.model, e.action.window, "menu-bar-extra", "status-open") == "on";
        e.model.set(
            store_key(e.action.window, "menu-bar-extra", "status-open"),
            if open { ":off" } else { ":on" },
        );
    });
    let bar = view! {
        <Row align={Align::Center} gap={6.0} padding={8.0} radius={8.0} background_role={ColorRole::Control}>
            <Text text="Status panel"/>
            <Spacer flex={1.0}/>
            <Button key={toggle} action={toggle} label="Project Atlas" variant={ButtonVariant::Ghost}
                    leading={Node::spacer().width(8.0).height(8.0).radius(4.0).background_role(ColorRole::Positive)}/>
        </Row>
    };
    let panel = open.then(|| view! {
        <Popover id={GlobalId::new(40)} anchor={toggle} label="Status panel" on_dismiss={toggle}>
            <Column gap={8.0}>
                <Text text="Project Atlas is active"/>
                <Button key={43} action={toggle} label="Hide"/>
            </Column>
        </Popover>
    });
    view! { <View>{bar}{panel}</View> }
}
```

## Методы

- `new` (`(title, WindowSpec)`) — Имя системного пункта и окно для его содержимого.
- `icon` (`impl Into<PathBuf>`) — Путь к изображению AppKit или ICO для Windows.
- `Application::menu_bar_extra` (`MenuBarExtra`) — Регистрирует системный значок в нативном хосте.

### Панель системного значка

Подключите `MenuBarExtra` через `menu_bar_extra`. Нажатие на системный значок открывает окно со сценой FFCrate.

### Работа после закрытия окна

Службы `Worker` продолжают работать, пока запущено приложение с системным значком. Добавьте в меню команду выхода, чтобы пользователь мог завершить приложение.

[Rust API](/api/rust/ffcrate/desktop/struct.MenuBarExtra.html)
