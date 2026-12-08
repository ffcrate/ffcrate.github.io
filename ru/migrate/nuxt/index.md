# Nuxt - FFCrate

Выберите маршрут Nuxt и сохраните режим отрисовки, начальные данные и адрес.

## Соответствия API

| В исходном проекте | В FFCrate |
| --- | --- |
| `pages/[id].vue, NuxtLayout, useRoute` | `file_routes!, LayoutMatch, recognize` |
| `useAsyncData, refreshNuxtData` | Resource, последовательность запросов |
| `server/api, runtimeConfig, routeRules` | HTTP API и конфигурация на сервере |
| `defineNuxtPlugin, useState, route middleware` | Services, Scope, политика маршрута |
| `ClientOnly, payload, prerender` | DOM-сессия, начальная Model, fallback |

## Как перенести

Перенесите один экран на тех же входных данных.

### Pages, layouts и params

Keep the public route and pass the matched id into the page. Both views render the same heading from that parameter.

```vue
<script setup lang="ts">
const route = useRoute();
</script>

<template>
  <h1>Order {{ route.params.id }}</h1>
</template>
```

`route_title.rs`

```rust
fn order_page(id: &str) -> ffcrate::Node {
    ffcrate::view! { <Heading level={1} text={format!("Order {id}")}/> }
}
```

**Что проверить**

Open /orders/42 with the route registered. Verify the heading Order 42 and separately check the host's missing-route response.

### useAsyncData и актуальные данные

Определите параметры ключа, момент начального снимка и поведение повторного запроса. Подпись текущей операции храните в модели экрана.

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

Смените параметр до завершения запроса, затем дождитесь обоих ответов.

### Nitro и серверные данные

Оставьте внутренние переменные окружения у сервера, публичную проекцию передавайте в UI. Укажите статус, заголовки и тело каждого маршрута.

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

Убедитесь, что 401 и редирект совпадают и публичная сборка не содержит серверных переменных.

### Плагины, состояние и middleware

Переведите инъекции в типизированные Rust-сервисы. Источник состояния для SSR выделите отдельно. Защитные проверки выполняйте в нужном хосте и на сервере.

`services.rs`

```rust
use ffcrate::{Node, hooks::Scope, view};
use std::rc::Rc;

struct WorkspaceName(&'static str);

fn workspace(cx: &mut Scope<'_>) -> Node {
    let label = cx
        .use_service::<WorkspaceName>()
        .map_or("Personal", |name| name.0);
    view! { <Text text={label} /> }
}

fn project(cx: &mut Scope<'_>) -> Node {
    cx.provide_services(
        |services| services.insert(Rc::new(WorkspaceName("Design"))),
        |cx| cx.child("workspace", workspace),
    )
}
```

**Что проверить**

Подмените API в тесте и проверьте разные полномочия.

[Документация к примеру](/ru/libraries/hooks/#api)

### Гидратация и пререндеринг

Только клиентские функции запускайте после монтирования. Пререндерьте публичные URLs с тем же языком и данными, что прочитает браузер.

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

Проверьте одинаковые подписи до и после Wasm и прямой переход при отключённой сети.

[Документация к примеру](/ru/libraries/web/)

61 190 звёзд GitHub на 2026-12-04. [Источник показателя](https://github.com/nuxt/nuxt)

## Сравнение с FFCrate

### HTML и файловые страницы

#### `Nuxt`

Nuxt связывает pages, layouts и нагрузку SSR в одной экосистеме Vue.

[Документация](https://nuxt.com/docs)

#### FFCrate

FFCrate связывает типизированные Rust-маршруты с Scene и генерирует тот же интерфейс для native и Web. Для веба доступны HTML-экспорт и гидратация.

[Документация FFCrate](/ru/guides/web/)

### Переход между экранами

#### `Nuxt`

Nuxt сохраняет общий layout и загружает данные маршрута через свои composables.

[Документация](https://nuxt.com/docs/4.x/getting-started/data-fetching)

#### FFCrate

FFCrate хранит снимок экрана в NavigationStack и допускает разделение между чистой моделью, загрузчиком и отдельным хостом.

[Документация FFCrate](/ru/libraries/routing/)

## Исходное поведение

Запишите pages, route rules, Nitro endpoints, useAsyncData, payload и серверные редиректы для одной страницы.

## Перенос представления

Сопоставьте pages с файловым router FFCrate. Отдайте HTML из SSR-хоста FFCrate за прежним origin и создайте такой же первичный снимок для DOM/Wasm.

## Данные и хост

Вынесите Nuxt server/api в прежний сервис или контракт HTTP, сохранив кеширование и заголовки. Разделите браузерное и серверное состояние, обновление данных и обработку ошибок.

## Сравнение двух версий

Выполните запросы с и без cookies, сравните pre-render и клиентский переход, воспроизведите stale payload и истечение TTL.

[Документация](https://nuxt.com/docs)

## Библиотеки и инструменты

- [Tailwind CSS](/ru/migrate/nuxt/tailwind/index.md)
- [Nuxt и Nitro](/ru/migrate/nuxt/nuxt/index.md)
- [Самый сильный](/ru/migrate/nuxt/vitest/index.md)
- [Пиния](/ru/migrate/nuxt/pinia/index.md)
- [Маршрутизатор Vue](/ru/migrate/nuxt/vue-router/index.md)
- [Vue I18n](/ru/migrate/nuxt/vue-i18n/index.md)
