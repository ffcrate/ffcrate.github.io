# Угловой маршрутизатор FFCrate

Библиотека · Частичное покрытие

7 426 634 загрузок npm · @angular/router за 2026-11-26 – 2026-12-02. [Источник показателя](https://api.npmjs.org/downloads/point/2026-11-26:2026-12-02/@angular/router)

## Соответствия API

| В исходном проекте | В FFCrate |
| --- | --- |
| `Routes, :id, RouterOutlet` | `file_routes!, recognize, layout` |
| `canActivate, resolve, Router.navigate` | явная проверка, Resource, переход |

## Как перенести

Перенесите Route tree, guards, resolver и outlet в типизированные пути и окно/стек. Слой авторизации должен знать restored route и обрабатывать навигацию при обновлении сессии.

### Конфигурация и вложенный outlet

Перенесите сегменты и порядок 404. Параметры запроса обрабатывайте как часть URL, типизируйте параметры пути.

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

Откройте вложенный URL напрямую и проверьте layout.

### Guard, resolver и редиректы

Сохраните разрешения и обязательную загрузку до готовности. Полученный результат применяйте только к активному экземпляру маршрута.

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

Отмените pending переход и проверьте, что предыдущая сцена сохранилась.

## Проверка результата

Проверьте canDeactivate для формы, вложенный URL, reload на SSR и редирект после входа.

## Что поддерживается в FFCrate

Автоматическая загрузка Angular Route modules и DI guards не выполняются в Rust.

[Документация FFCrate](/ru/libraries/routing/) · [Первоисточник](https://angular.dev/guide/routing)
