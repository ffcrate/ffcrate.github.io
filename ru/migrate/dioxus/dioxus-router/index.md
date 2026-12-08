# Маршрутизатор Dioxus FFCrate

Библиотека · Частичное покрытие

## Соответствия API

| В исходном проекте | В FFCrate |
| --- | --- |
| `Routable, Route, Layout` | file_routes!, recognize и типизированный параметр |
| `Link, use_navigator, navigation history` | `Link, NavigationStack, deep links` |

## Как перенести

Сопоставьте Routable enum, outlet и use_navigator с файлами маршрутов, типизированными аргументами и NavigationStack. Переиспользуйте общие парсеры сегментов.

### Типы, enum и nested routes

Сохраните форму URL и сопоставление маршрута, не полагайтесь на совместимость макросов. Перенесите nested layouts по веткам.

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

Проверьте 404, percent-encoded параметры и вложенный сегмент.

### Link и Navigator

Сравните stack/window scoping, браузерный Back и адресную строку. Передайте каждому экземпляру собственный ключ.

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

Проверьте push, replace и восстановление предыдущей записи.

[Документация к примеру](/ru/libraries/routing/)

## Проверка результата

Проверьте layout вложенности, Back, interop глубокой ссылки и сохранение параметров.

## Что поддерживается в FFCrate

Дерево и макрос маршрутизации Dioxus не совместимы с FFCrate напрямую.

[Документация FFCrate](/ru/libraries/routing/) · [Первоисточник](https://dioxuslabs.com/learn/0.7/essentials/router/)
