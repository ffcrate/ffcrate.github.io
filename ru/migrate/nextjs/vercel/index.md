# Версельная платформа FFCrate

Сервис · Нужен адаптер

## Соответствия API

| В исходном проекте | В FFCrate |
| --- | --- |
| `vercel.json, rewrites, output` | статический экспорт и правила HTTP |
| `Serverless Functions, Edge, env` | серверный endpoint и конфигурация |

## Как перенести

Определите edge/node runtime, headers, redirects и пути публичных ассетов. Static export можно разместить на статическом хостинге, SSR запускать своим сервисом с теми же URL.

### Хостинг, статика и redirects

Сохраните canonical path и rewrite для SPA. SSR обработчик разместите там, где он может выполнить хост приложения.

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

Откройте глубокий путь без предшествующего перехода.

[Документация к примеру](/ru/libraries/web/)

### Серверные функции и secrets

Оставьте server-only конфигурацию в среде выполнения и проверяйте маршрутизацию API независимо от UI.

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

Проверьте cold request и убедитесь, что секреты отсутствуют в клиентском экспорте.

## Проверка результата

Проверьте fallback rewrite, корректный Content-Type WASM, cache-control, отключение сети и прямые ссылки.

## Что поддерживается в FFCrate

Vercel-specific SSR/edge runtime API и ISR остаются в существующем бэкенде.

[Документация FFCrate](/ru/guides/web/) · [Первоисточник](https://vercel.com/docs)
