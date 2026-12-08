# React Server Components / Серверные действия FFCrate

API и стандарты · Нужно добавить

## Соответствия API

| В исходном проекте | В FFCrate |
| --- | --- |
| `Server Component, use client` | `DOM SSR, Model, hydration` |
| `Server Action, use server, revalidatePath` | документированный endpoint и Result |

## Как перенести

Отделите RSC-поток, теги revalidation и мутации от UI. Сохраните Server Actions в API старого сервера. Перенесите страницу на SSR с детерминированным состоянием для Wasm.

### Серверное дерево и клиентский остров

Передавайте публичное представление модели в HTML. Клиентские события принадлежат Wasm после гидратации, серверный код остаётся серверным.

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

Сравните HTML без JS и первые значения после запуска Wasm.

[Документация к примеру](/ru/libraries/web/)

### Мутации и серверные границы

Оставьте авторизацию и мутацию у сервера, браузеру отдавайте только допустимый контракт. Инвалидацию кеша задайте явно.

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

Отправьте запись без сессии, затем повторите с действующей.

## Проверка результата

Проверьте identity cookie, CSRF, статус failed action и HTML/клиент на одинаковых входных данных.

## Что поддерживается в FFCrate

FFCrate SSR выдаёт HTML и не понимает React Flight, Server Actions wire protocol или ISR.

[Документация FFCrate](/ru/guides/web/) · [Первоисточник](https://nextjs.org/docs/app/getting-started/server-and-client-components)
