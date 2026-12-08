# AppLink

Проверьте URI и передайте его приложению, зарегистрированному для открытия ссылки.

Платформы — Веб-ссылка и обработчик macOS или Windows.

[Storybook Контроль](/playground/components/app-link/) · [Встроенный пример](/playground/embed/components/app-link/)

## JSX

```rust
use ffcrate::{DeepLink, Node, component, hooks::Scope, view};

#[component]
fn example(_cx: &mut Scope<'_>, link: &DeepLink) -> Node {
    view! { <AppLink link={link}><Text text="Return to the appendix"/></AppLink> }
}
```

## Пример

```rust
use ffcrate::{Align, BuiltinIcon, DeepLinks, GlobalId, IconSize, Node, component, hooks::Scope, view};

#[component]
fn app_link(cx: &mut Scope<'_>) -> Node {
    let stage = use_state(|| 0_u8);
    let open = on_press(|e| stage.set(e, 1));
    let confirm = on_press(|e| stage.set(e, 2));
    let cancel = on_press(|e| stage.set(e, 0));
    let links = DeepLinks::new("ffcrate-preview", "app", open).unwrap();
    let link = links.url("/session?state=verified").unwrap();
    let trigger = view! {
        <AppLink link={&link} key={open} action={open}>
            <Row align={Align::Center} gap={4.0}>
                <Text text="Open app"/>
                {BuiltinIcon::ExternalLink.render(IconSize::Xs)}
            </Row>
        </AppLink>
    };
    let content = match *stage.get() {
        1 => Some(view! {
            <Dialog id={GlobalId::new(36)} title="Open the application?" on_dismiss={cancel}>
                <Button key={confirm} action={confirm} label="Continued"/>
            </Dialog>
        }),
        2 => Some(view! { <Text text={format!("Received link {}", link.path())}/> }),
        _ => None,
    };
    view! {
        <View class="items-center gap-2">{trigger}{content}</View>
    }
}
```

## Методы

- `DeepLinks::new` (`(scheme, authority, action)`) — Создаёт конфигурацию обработчика URI.
- `DeepLinks::url` (`&str → Option<DeepLink>`) — Формирует адрес из пути и параметров.
- `Node::app_link` (`&DeepLink → Node`) — Выводит ссылку на зарегистрированную схему в браузере.

### Возврат из браузера

Настройте одинаковую схему URI в приложении и системном пакете. Страница завершения входа может вывести ссылку возврата. Браузер и ОС обрабатывают открытие зарегистрированного обработчика.

### Получение параметров

`DeepLinks` проверяет схему, получателя и синтаксис адреса. После получения callback отдельно проверьте назначение маршрута и параметры сессии. Для входа сопоставьте `state` со значением, которое приложение сохранило при старте.

[Rust API](/api/rust/ffcrate/struct.Node.html#method.app_link)
