# SvelteKit → FFCrate

Фреймворк · Частичное покрытие

20 936 звёзд GitHub на 2026-12-04. [Источник показателя](https://github.com/sveltejs/kit)

## Соответствия API

| В исходном проекте | В FFCrate |
| --- | --- |
| `+page, +layout, +error` | file_routes!, recognize и fallback |
| `load, +page.server, actions` | HTTP контракт, Resource и клиентский снимок |

## Как перенести

Снимите +layout/+page, load, actions и prerender. Страницы перенесите по URL, действия формы — на серверную границу, layout состояние — в отдельного владельца сцены.

### Файлы, layout и error

Сохраните параметры и контент общего layout. Назначьте серверу корректный HTTP статус и содержимое ошибки.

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

Откройте прямую ссылку с действительным и недействительным параметром.

### Load, form actions и SSR

Перенесите загрузку SSR и обработчик формы независимо. В UI явно обработайте pending, ошибку и повтор.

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

Проверьте форму без JS и после загрузки Wasm, если это часть продукта.

## Проверка результата

Сравните Submit без JS и в SPA, ошибки валидации, статус redirect и возврат назад.

## Что поддерживается в FFCrate

Обработку load и server-action SvelteKit нельзя подставить автоматически.

[Документация FFCrate](/ru/guides/web/) · [Первоисточник](https://svelte.dev/docs/kit/introduction)
