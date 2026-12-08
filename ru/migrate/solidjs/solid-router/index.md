# Твердый маршрутизатор FFCrate

Библиотека · Частичное покрытие

1 333 звёзд GitHub на 2026-12-04. [Источник показателя](https://github.com/solidjs/solid-router)

## Соответствия API

| В исходном проекте | В FFCrate |
| --- | --- |
| `Router, Route, useParams` | file_routes!, LayoutMatch и Match::param |
| `useNavigate, query, action` | Resource, переход и контракт HTTP |

## Как перенести

Сопоставьте URL pattern, параметры и data hooks. Данные загружайте отдельно от построения дерева и фиксируйте зависимые запросы на смене ключа маршрута.

### Route, params и layout

Сохраните динамические сегменты и fallback. Общий layout создайте отдельно от страниц, где нужен сохранённый draft.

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

Откройте URL напрямую, затем смените дочерний маршрут.

### Query и навигационные действия

Проверяйте актуальность результата источника по ключу маршрута. Старый запрос можно отменить, но UI всё равно сверяет ID.

`query_result.rs`

```rust
#[derive(Default)]
struct Query<T> {
    active: u64,
    result: Option<Result<T, String>>,
}

impl<T> Query<T> {
    fn start(&mut self) -> u64 {
        self.active += 1;
        self.active
    }

    fn finish(&mut self, ticket: u64, result: Result<T, String>) -> bool {
        if self.active != ticket {
            return false;
        }
        self.result = Some(result);
        true
    }
}
```

**Что проверить**

Вернитесь назад в момент загрузки.

## Проверка результата

Проверьте вложенный переход с параметром, отмену предыдущей загрузки и прямой SSR.

## Что поддерживается в FFCrate

Мелкозернистое отслеживание ресурсов и preloading Solid Router имеют собственную семантику.

[Документация FFCrate](/ru/libraries/routing/) · [Первоисточник](https://docs.solidjs.com/solid-router)
