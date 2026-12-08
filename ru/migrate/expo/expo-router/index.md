# Экспо роутер FFCrate

Библиотека · Частичное покрытие

12 051 432 загрузок npm · expo-router за 2026-11-26 – 2026-12-02. [Источник показателя](https://api.npmjs.org/downloads/point/2026-11-26:2026-12-02/expo-router)

## Соответствия API

| В исходном проекте | В FFCrate |
| --- | --- |
| `app, _layout.tsx, [id].tsx` | `file_routes!, LayoutMatch, recognize` |
| `router.push, router.replace, Tabs` | NavigationStack и модель вкладок |
| `Stack.Protected, Link, initialRouteName` | DeepLinks и проверка маршрута |

## Как перенести

Сопоставьте app/, именованные layout, динамические сегменты, стеки и защищённые маршруты. Передайте внешние URL через зарегистрированный deep link, а параметры — через типизированный API.

### Файлы, параметры и layouts

Сохраните публичные сегменты и layout. Route groups, default page и типизированный ID сопоставьте явно.

`route_params.rs`

```rust
use ffcrate::{Node, View, file_routes, routing, view};

// index.rs exports PAGE = "orders"; orders/[id].rs exports PAGE = "order".
file_routes!("examples/migration_routes", ROUTES, &'static str);

fn screen(view: &View) -> Node {
    let title = match routing::recognize(ROUTES, &view.route) {
        Some(route) => match route
            .param("id")
            .and_then(|id| id.parse::<u64>().ok())
            .filter(|id| *id > 0)
        {
            Some(id) => format!("Order {id}"),
            None if route.route.page == "orders" => "Orders".to_owned(),
            None => "Order not found".to_owned(),
        },
        None => "Page not found".to_owned(),
    };
    view! { <Heading level={1} text={title} /> }
}
```

**Что проверить**

Прямой URL открывает нужное содержимое и оболочку.

### Переходы, вкладки и возврат

Выберите, когда создавать новую запись и когда заменять верхнюю. У каждой вкладки определите состояние её стека.

`routing.rs`

```rust
use ffcrate::{NavigationStack, Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let window = cx.window();
    let open = on_press(|e| {
        NavigationStack::load(e.model, window, "orders", "/orders/").push(e.model, "/orders/42/");
    });
    let back = on_press(|e| {
        NavigationStack::load(e.model, window, "orders", "/orders/").pop(e.model);
    });
    let stack = NavigationStack::load(cx.model(), window, "orders", "/orders/");
    let detail = stack.can_pop();
    let page = stack.current();
    let (action, caption) = if detail {
        (back, "Back to")
    } else {
        (open, "Open Project Atlas")
    };

    stack.render(|screen| {
        let input = if detail {
            view! { <Spacer/> }
        } else {
            view! { <Input key={screen.key(1)} placeholder="List draft"/> }
        };
        view! {
            <Column gap={8.0}>
                <Text text={page.route()}/>{input}
                <Button key={action} action={action} label={caption}/>
            </Column>
        }
    })
}
```

**Что проверить**

При Back после replace проверьте отсутствие предыдущей страницы.

[Документация к примеру](/ru/libraries/routing/)

### Защищённые маршруты и диплинки

Проверяйте тип и содержимое внешнего URL. Держите URL ожидающего экрана до завершения входа, а авторизацию API — на сервере.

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

Повторите вход с холодного запуска и возврат от закрытого браузера.

## Проверка результата

Проверьте пересылку ссылки, маршруты внутри вкладки, запуск с открытой авторизацией и SSR для публичного URL.

## Что поддерживается в FFCrate

Примитивы маршрутов есть. NativeTabs, guards и некоторые layout-конструкции разнятся по API.

[Документация FFCrate](/ru/libraries/routing/) · [Первоисточник](https://docs.expo.dev/router/introduction/)
