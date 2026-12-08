# go_router - FFCrate

Библиотека · Частичное покрытие

## Соответствия API

| В исходном проекте | В FFCrate |
| --- | --- |
| `GoRoute, goNamed, pathParameters` | `file_routes!, Match::param` |
| `ShellRoute, StatefulShellRoute, redirect` | LayoutMatch, стек на вкладку, guard |

## Как перенести

Сопоставьте GoRoute/ShellRoute/redirect, path и query с файлами маршрутов, вложенным UI и auth-гейтом. Проверьте два независимых стека для tab-shell.

### Путь и параметры

Сохраните URL и именованные переходы как функции построения адреса. Параметр очистите и проверьте до запроса.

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

Сравните прямой вход и неправильный order ID.

### Shell, redirect и сохранённость

Опишите, какой stack сохраняется для каждого shell branch. Перед direct link примените правило авторизации.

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

Переключите вкладки, проверьте redirect и Back.

[Документация к примеру](/ru/libraries/routing/)

## Проверка результата

Сравните прямой URL, Back, сохранение стека вкладки и deferred deep link после логина.

## Что поддерживается в FFCrate

Вложенные shell-ветки и их восстановление нужно выразить явно.

[Документация FFCrate](/ru/libraries/routing/) · [Первоисточник](https://pub.dev/packages/go_router)
