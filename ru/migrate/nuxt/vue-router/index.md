# Vue Router — FFCrate

Библиотека · Можно перенести

4 715 звёзд GitHub · Vue Router 4 на 2026-12-04. [Источник показателя](https://github.com/vuejs/router)

## Соответствия API

| В исходном проекте | В FFCrate |
| --- | --- |
| `createRouter, path, useRoute` | `file_routes!, recognize` |
| `RouterView, beforeEach, KeepAlive` | `LayoutMatch, NavigationStack, guard` |

## Как перенести

Привяжите именованные пути, вложенный outlet и параметры к таблице маршрутов FFCrate и Slot. Храните сценарии с beforeEach как проверку в маршрутизаторе приложения.

### Маршруты и параметры

Сохраните специфичность маршрутов, параметр с типом и 404. Именованные маршруты оформите функциями формирования ссылки.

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

Сравните статические и динамические пересечения путей.

### RouterView, guards и Back

Опишите, какая страница переживает переход и какая проверка блокирует вход. KeepAlive выразите данными экземпляра в стеке.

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

Отмените вход из guard и проверьте историю.

[Документация к примеру](/ru/libraries/routing/)

## Проверка результата

Проверьте base path, смену параметра у того же экземпляра, guard и работу истории.

## Что поддерживается в FFCrate

Загрузка компонентов и keep-alive Vue заменяются управлением идентичностью экрана в NavigationStack.

[Документация FFCrate](/ru/libraries/routing/) · [Первоисточник](https://router.vuejs.org/guide/)
