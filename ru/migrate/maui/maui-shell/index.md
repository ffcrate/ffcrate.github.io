# .NET MAUI Shell - FFCrate

API и стандарты · Частичное покрытие

## Соответствия API

| В исходном проекте | В FFCrate |
| --- | --- |
| `GoToAsync, Routing.RegisterRoute, QueryProperty` | file_routes!, recognize и DTO |
| `ShellItem, ShellSection, PopAsync` | NavigationStack на область |

## Как перенести

Сопоставьте URI, route hierarchy, flyout и tabs с ключами FFCrate. Перенесите один route в существующий хост, остальные группы держите в отдельных стеках.

### Маршруты и query

Восстановите точный URL и согласованный parameter bag с проверкой типов. Не передавайте объекты Shell в Rust ABI.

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

Проверьте прямой вход с валидным и невалидным параметром.

### Вкладки, stack и возвращение

Распределите стеки вкладок по состоянию. Команды возврата определите для каждой глубины и временных диалогов.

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

Смените вкладку и вернитесь к предыдущей позиции.

[Документация к примеру](/ru/libraries/routing/)

## Проверка результата

Проверьте back stack, deferred link, восстановление вкладок и порядок подписок.

## Что поддерживается в FFCrate

FFCrate не создаёт нативный .NET MAUI Shell. Шаблон панели реализуйте в Node.

[Документация FFCrate](/ru/libraries/routing/) · [Первоисточник](https://learn.microsoft.com/en-us/dotnet/maui/fundamentals/shell/)
