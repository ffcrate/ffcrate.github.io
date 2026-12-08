# Dioxus Fullstack — FFCrate

API и стандарты · Нужен адаптер

## Соответствия API

| В исходном проекте | В FFCrate |
| --- | --- |
| `#[server], server context, fullstack` | типизированный HTTP порт и сервер |
| `SSR, hydration, server_cached` | DOM SSR и начальная Model |

## Как перенести

Оставьте серверные Rust функции отдельно, экспортируйте их через привычные URL и DTO. Соберите SSR FFCrate с тем же payload, проверьте соответствие build и клиентского состояния.

### Server functions и auth

Перенесите URL и контракт тела, сохраните авторизацию и обработку статусов. Один интерфейс позволяет использовать разные адаптеры у SSR и клиента.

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

Проверьте отсутствие сессии и недоступность сервера.

### HTML, hydration и данные

Выберите публичный начальный снимок и стабильные ключи. Кеш на сервере ограничьте областью запроса или безопасным общим контентом.

`web.rs`

```rust
use ffcrate::{ActionKind, ColorRole, Node, component, hooks::Scope, view, web::Dom};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let title = use_state(|| String::from("Design & review"));
    let change = on(ActionKind::Change, |e| {
        title.set(e, e.action.value.clone())
    });

    let page = view! { <Heading level={2} text={title.get().as_str()}/> };
    let html = Dom::new(&page).html();
    view! {
        <Column gap={10.0}>
            <Field key={change} action={change} label="Heading" value={title.get().as_str()}/>
            {page}
            <Text wrap={true} text={html} color_role={ColorRole::Secondary}/>
        </Column>
    }
}
```

**Что проверить**

Сравните HTML, гидратацию и две разные сессии.

[Документация к примеру](/ru/libraries/web/)

## Проверка результата

Проверьте cookies и 401, reconnection, прямое открытие URL и hydration mismatch.

## Что поддерживается в FFCrate

Механизм server_fn, автоматическая сериализация и серверные хуки Dioxus не импортируются.

[Документация FFCrate](/ru/guides/web/) · [Первоисточник](https://dioxuslabs.com/learn/0.7/essentials/fullstack/)
