# Nuxt и Nitro → FFCrate

Фреймворк · Частичное покрытие

61 190 звёзд GitHub · Nuxt на 2026-12-04. [Источник показателя](https://github.com/nuxt/nuxt)

## Соответствия API

| В исходном проекте | В FFCrate |
| --- | --- |
| `pages, layouts, route middleware` | file_routes!, LayoutMatch и проверка доступа |
| `server/api, useFetch, runtimeConfig` | HTTP сервис и SSR данные |

## Как перенести

Разделите pages/layouts, middleware, server routes и payload. Переносите браузерное дерево отдельно. Nitro HTTP и server routes можно сохранить за стабильным API.

### Pages, layouts и middleware

Сопоставьте динамические сегменты и fallback layout. Навигационную проверку и авторизацию запроса реализуйте на их исходных границах.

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

Проверьте прямой вход без сессии и reload после авторизации.

### Nitro, load и общие типы

Сохраните Nitro, пока есть его consumers. Клиенту отдавайте только публичную конфигурацию и ответ с согласованным статусом.

`http_client.rs`

```rust
use std::{collections::BTreeMap, time::Duration};

struct Request {
    method: &'static str,
    path: String,
    headers: BTreeMap<&'static str, String>,
    body: Vec<u8>,
    timeout: Duration,
}

struct Response {
    status: u16,
    body: Vec<u8>,
}

#[derive(Debug, PartialEq, Eq)]
enum Error {
    Transport(String),
    Status(u16),
}

// Supply an OS or browser adapter with your request/response semantics.
trait Http {
    fn send(&self, request: Request) -> Result<Response, String>;
}

fn load_order(http: &dyn Http, id: u64, token: &str) -> Result<Vec<u8>, Error> {
    let response = http
        .send(Request {
            method: "GET",
            path: format!("/api/orders/{id}"),
            headers: BTreeMap::from([
                ("accept", "application/json".to_owned()),
                ("authorization", format!("Bearer {token}")),
            ]),
            body: Vec::new(),
            timeout: Duration::from_secs(8),
        })
        .map_err(Error::Transport)?;
    match response.status {
        200..=299 => Ok(response.body),
        status => Err(Error::Status(status)),
    }
}
```

**Что проверить**

Сравните SSR статус, тело и редирект на старом и новом пути.

## Проверка результата

Сравните ответ без JS, SEO, redirect, TTL, front-end history и pre-render для динамических путей.

## Что поддерживается в FFCrate

FFCrate SSR и static export есть, Nitro middleware и автоматическая сериализация server state не подставляются.

[Документация FFCrate](/ru/guides/web/) · [Первоисточник](https://nuxt.com/docs)
