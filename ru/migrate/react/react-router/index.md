# React Router — FFCrate

Библиотека · Можно перенести

56 660 звёзд GitHub на 2026-12-04. [Источник показателя](https://github.com/remix-run/react-router)

## Соответствия API

| В исходном проекте | В FFCrate |
| --- | --- |
| `createBrowserRouter, useParams, path params` | `file_routes!, recognize, Match::param` |
| `Outlet, index route, useOutletContext` | `_layout.rs, LayoutMatch, Context` |
| `loader, action, redirect, errorElement` | контракт маршрута, Result, Suspense |
| `Link, useNavigate, replace, back` | Link, NavigationStack, системная история |

## Как перенести

Сохраните URL, параметры пути и запроса в таблице маршрутов. Данные загружайте через сервис, а состояние загрузки храните в сцене.

### Route, params и Not Found

Задайте путь /orders/:id/ из файла orders/[id].rs и проверьте преобразование параметра до загрузки. У браузерного endpoint оставьте код ответа 404 для неизвестных страниц.

```tsx
import { createBrowserRouter, useParams } from "react-router";

function Order() {
  const { id } = useParams();
  return <h1>Order {id}</h1>;
}

export const router = createBrowserRouter([
  { path: "/", element: <h1>Orders</h1> },
  { path: "/orders/:id", element: <Order /> },
  { path: "*", element: <h1>Page not found</h1> },
]);
```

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

Откройте /orders/1042/, /orders/no-id/ и произвольный путь.

### Вложенные layout и состояние

Разместите общий заголовок и контекст в layout ветки. Ветку index создайте отдельно. Контекст для дочерней сцены должен предоставляться и при dispatch.

`context.rs`

```rust
use ffcrate::{
    Node, component,
    hooks::{Context, Scope},
    view,
};

static WORKSPACE: Context<&'static str> = Context::new("example.workspace", || "Unassigned");

#[component]
fn badge(cx: &mut Scope<'_>) -> Node {
    let workspace = use_context(&WORKSPACE);
    view! { <Text text={*workspace} /> }
}

#[component]
fn page(cx: &mut Scope<'_>) -> Node {
    let personal = use_state(|| false);
    let switch = on_press(|event| personal.update(event, |value| !value));
    let workspace = if *personal.get() { "Personal" } else { "Team" };
    let badge = cx.provide_context(&WORKSPACE, workspace, |cx| cx.child("badge", badge));
    view! {
        <View class="gap-2">
            {badge}
            <Button action={switch} label="Switch workspace" />
        </View>
    }
}
```

**Что проверить**

Перейдите между дочерними страницами и проверьте общий черновик.

[Документация к примеру](/ru/libraries/hooks/#api)

### Loader, action и перенаправление

Перенесите загрузку до готовности Widget и отправку действия отдельно. Состояние HTTP перенаправления возвращайте из веб-хоста.

`suspense.rs`

```rust
use ffcrate::{Node, Resource, component, view};

#[component]
fn order(resource: &Resource<Result<String, String>>) -> Node {
    view! {
        <Suspense fallback={<Text>Loading order...</Text>}>
            {order_result(resource.read()?.as_ref())}
        </Suspense>
    }
}

fn order_result(result: &Result<String, String>) -> Node {
    result.as_ref().map_or_else(
        |error| view! { <Text class="text-danger">{error}</Text> },
        |title| view! { <Heading level={1}>{title}</Heading> },
    )
}
```

**Что проверить**

Проверьте ошибку загрузки, успешную отправку и смену URL после 303.

### Link, переходы и Back

Выберите замену записи либо добавление в стек. Для Web требуется адрес и браузерный Back, а для native — ключ экземпляра записи.

`navigation_stack.rs`

```rust
use ffcrate::{NavigationStack, Node, component, hooks::Scope, view};

#[component]
fn navigation_stack(cx: &mut Scope<'_>) -> Node {
    let window = cx.window();
    let root = knob(cx, "navigation-stack", "start").to_owned();
    let stack_name = format!("storybook-nav:{root}");
    let next = on_press(|e| {
        NavigationStack::load(e.model, window, &stack_name, &root).push(e.model, "details");
    });
    let previous = on_press(|e| {
        NavigationStack::load(e.model, window, &stack_name, &root).pop(e.model);
    });
    let stack = NavigationStack::load(cx.model(), window, &stack_name, &root);
    stack.render(|screen| {
        if stack.can_pop() {
            view! {
                <Column gap={10.0}>
                    <Text text="Project Atlas"/>
                    <Button key={previous} action={previous} label="Back to"/>
                </Column>
            }
        } else {
            view! {
                <Column gap={10.0}>
                    <Text text={screen.route()}/>
                    <Input key={screen.key(1)} placeholder="Black before the passage"/>
                    <Button key={next} action={next} label="Opening details"/>
                </Column>
            }
        }
    })
}
```

**Что проверить**

После replace не должно остаться промежуточного экрана в истории.

[Документация к примеру](/ru/components/navigation-stack/)

## Проверка результата

Откройте вложенный URL напрямую. Проверьте перенаправление, возврат назад и гидратацию после перезагрузки.

## Что поддерживается в FFCrate

Файловые маршруты и NavigationStack дают сопоставление маршрутов и состояние посещений. Loaders и actions React Router перенесите в слой данных и серверный код.

[Документация FFCrate](/ru/libraries/routing/) · [Первоисточник](https://reactrouter.com/start/modes)
