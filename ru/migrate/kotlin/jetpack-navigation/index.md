# Навигация AndroidX → FFCrate

Библиотека · Частичное покрытие

## Соответствия API

| В исходном проекте | В FFCrate |
| --- | --- |
| `NavHost, composable(), navArgument` | file_routes!, Route и проверка типа |
| `popBackStack, SavedStateHandle` | NavigationStack и восстановленный Model |

## Как перенести

Перепишите graph destinations, arguments, saved state handle и system back в маршруты и NavigationStack. Сохраните App Link фильтры и идентификаторы для холодного старта.

### NavGraph и route arguments

Конфигурацию графа разделите на file routes, layout и явное чтение параметра. Допустимые цели deep link перечислите заранее.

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

Проверьте обязательный параметр и 404.

### SavedStateHandle и Android Back

Передайте состояние записи к её instance key. Сохраните отдельно обработку аппаратной кнопки и системной активации.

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

Проверьте Back с восстановленным экраном после перезапуска.

[Документация к примеру](/ru/libraries/routing/)

## Проверка результата

Прогоните restart, deep link к вложенному экрану и системный Back с открытой клавиатурой.

## Что поддерживается в FFCrate

Predictive back и автоматическая сериализация savedStateHandle требуют проверки и адаптера.

[Документация FFCrate](/ru/libraries/routing/) · [Первоисточник](https://developer.android.com/guide/navigation)
