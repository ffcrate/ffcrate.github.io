# Next.js → FFCrate

Перенесите один URL. Зафиксируйте, какие данные приходят с сервера и какие действия выполняются в браузере.

## Соответствия API

| В исходном проекте | В FFCrate |
| --- | --- |
| `app/page.tsx, [id], layout.tsx` | `file_routes!, recognize, render_layouts` |
| `Server / Client Components, hydration` | DOM Session, серверный снимок |
| `use server, route.ts, cookies` | серверный HTTP-контракт и адаптер UI |
| `fetch cache, revalidateTag, router.refresh` | правила кеширования и инвалидации |
| `output: export, middleware, redirects` | экспорт FFCrate и HTTP-роутинг |

## Как перенести

Перенесите один экран на тех же входных данных.

### Файлы страниц, динамика и Layout

Keep the public route and pass the matched id into the page. Both views render the same heading from that parameter.

```tsx
export default async function OrderPage(
  { params }: { params: Promise<{ id: string }> },
) {
  const { id } = await params;
  return <h1>Order {id}</h1>;
}
```

`route_title.rs`

```rust
fn order_page(id: &str) -> ffcrate::Node {
    ffcrate::view! { <Heading level={1} text={format!("Order {id}")}/> }
}
```

**Что проверить**

Open /orders/42 with the route registered. Verify the heading Order 42 and separately check the host's missing-route response.

### SSR, клиентские границы и гидратация

Перенесите построение HTML на основе Model и передайте клиенту тот же публичный снимок. Клиентские события запускайте после загрузки Wasm.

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

Сравните заголовок и данные до JS и после гидратации, включая экранирование.

[Документация к примеру](/ru/libraries/web/)

### Server Actions и route handlers

Оставьте серверные мутации, сессию и авторизацию на сервере. Обрабатывайте HTTP-статус и прикладную ошибку, а в SSR снимок передавайте безопасно.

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

Проверьте 401, 403, конфликт записи и повторное открытие маршрута.

### Fetch, revalidate и актуальность

Перечислите ключи и события, которые обновляют SSR и экран браузера. Отбрасывайте запоздавшие ответы и явно сбрасывайте устаревший серверный кеш.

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

После записи обновите только нужный заказ и проведите тест на поздний ответ.

### Статика, SPA и выпуск

Разделите статический контент, пользовательские данные и проксирование. Сохраните редиректы и статусные коды там, где их обслуживает сервер.

**Что проверить**

Отключите сеть после первого визита и проверьте только согласованные публичные страницы.

[Документация к примеру](/ru/libraries/web/)

143 948 звёзд GitHub на 2026-12-04. [Источник показателя](https://github.com/vercel/next.js)

## Сравнение с FFCrate

### HTML и клиентская сцена

#### `Next.js`

Next.js объединяет серверные и клиентские компоненты вокруг маршрутов и layouts App Router.

[Документация](https://nextjs.org/docs/app/getting-started/server-and-client-components)

#### FFCrate

FFCrate использует один Rust-тип сцены для серверного HTML и клиентского DOM. Тот же экран можно поднять в нативном хосте с отдельным адаптером HTTP.

[Документация FFCrate](/ru/guides/web/)

### Подготовка веб-артефакта

#### `Next.js`

Next.js поддерживает статический экспорт маршрутов и собственные правила сборки.

[Документация](https://nextjs.org/docs/app/guides/static-exports)

#### FFCrate

FFCrate упаковывает статические маршруты, Wasm, ассеты и сервис-воркер. Для простого проекта их можно разместить на статическом хостинге.

[Документация FFCrate](/ru/libraries/web/)

## Исходное поведение

Инвентаризируйте App/Pages Router, RSC, Server Actions, cookies, ISR и middleware. Зафиксируйте заголовки и HTML для одного публичного URL.

## Перенос представления

Пропустите выбранный URL через сервер/прокси к странице FFCrate SSR. Перенесите общие компоненты в Scene. Стейт первым рендером получайте через тот же контракт, который питает Wasm.

## Данные и хост

Оставьте Server Actions, revalidation, обработку сессии и ключи API в серверном слое. Явно задайте prefetch, статический экспорт и границу персонализированных данных.

## Сравнение двух версий

Сравните статус и заголовки, прямое открытие URL без JS, гидратацию, переадресацию авторизации и offline-режим только для публичных ресурсов.

[Документация](https://nextjs.org/docs/app/guides/migrating)

## Библиотеки и инструменты

- [драматург](/ru/migrate/nextjs/playwright/index.md)
- [Tailwind CSS](/ru/migrate/nextjs/tailwind/index.md)
- [Реакционный маршрутизатор](/ru/migrate/nextjs/react-router/index.md)
- [Запрос TanStack](/ru/migrate/nextjs/tanstack-query/index.md)
- [Зойд](/ru/migrate/nextjs/zod/index.md)
- [SWR](/ru/migrate/nextjs/swr/index.md)
- [Реагирование на компоненты сервера / Серверные действия](/ru/migrate/nextjs/server-components/index.md)
- [Версельская платформа](/ru/migrate/nextjs/vercel/index.md)
