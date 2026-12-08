# SolidJS — FFCrate

Перенесите сигналы и вычисляемые значения в состояние сцены. Проверьте, какие обновления меняют каждое представление.

## Соответствия API

| В исходном проекте | В FFCrate |
| --- | --- |
| `createSignal, createMemo` | `use_state, use_memo` |
| `Show, For, Index, props` | view!, Rust match и стабильные ключи |
| `createEffect, onCleanup, createRoot` | Scope::use_effect и cleanup |
| `createResource, Suspense, ErrorBoundary` | Resource<Result<T, E>>, Suspense в view! |
| `Solid Router, useParams, useNavigate` | `file_routes!, recognize, NavigationStack` |

## Как перенести

Перенесите один экран на тех же входных данных.

### Signals, memo и tracking

Store the search input. Both views filter the same three items using a trimmed, case-insensitive query.

```tsx
import { createMemo, createSignal } from "solid-js";

export function Materials() {
  const [query, setQuery] = createSignal("");
  const items = ["Paper", "Ink", "Cardboard"];
  const matches = createMemo(() =>
    items.filter(item => item.toLowerCase().includes(query().trim().toLowerCase())));
  return <>
    <label>Search materials <input value={query()} onInput={e => setQuery(e.currentTarget.value)} /></label>
    <p>{matches().join(", ")}</p>
  </>;
}
```

`materials.rs`

```rust
use ffcrate::{ActionKind, Node, component, hooks::Scope, view};

#[component]
fn materials(cx: &mut Scope<'_>) -> Node {
    let query = use_state(String::new);
    let edit = on(ActionKind::Change, |e| query.set(e, e.action.value.clone()));
    let filter = query.get().trim().to_lowercase();
    let found = ["Paper", "Ink", "Cardboard"]
        .into_iter()
        .filter(|item| item.to_lowercase().contains(&filter))
        .collect::<Vec<_>>()
        .join(", ");
    view! {
        <View>
            <Field action={edit} label="Search materials" value={query.get()}/>
            <Text text={found}/>
        </View>
    }
}
```

**Что проверить**

Type PA, then clear the field. Check the same matching items in both versions.

### Show, For и JSX

Отделите привязку к записи от привязки к индексу. При сортировке node идёт за записью, потому что ключ берётся из модели.

`composition.rs`

```rust
use ffcrate::{Node, view};

fn order_row(title: &str, urgent: bool) -> Node {
    view! {
        <Row class="items-center gap-2">
            <Text text={title}/>
            {if urgent { <Text text="Urgent"/> }}
        </Row>
    }
}
```

**Что проверить**

Проверьте сортировку с открытым редактированием.

### Эффекты, корневой scope и cleanup

Сделайте зависимости явными, зарегистрируйте эффект после commit и свяжите срок жизни ресурса с экземпляром.

`use_effect.rs`

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn editor(cx: &mut Scope<'_>) -> Node {
    let field = use_element_ref();
    use_effect((), move |commands| {
        field.focus(commands);
        None
    });
    view! { <Input reference={field} placeholder="Draft" /> }
}
```

**Что проверить**

При размонтировании и повторном входе ресурс открывается ровно по одному разу.

[Документация к примеру](/ru/libraries/hooks/#api)

### Resource, Suspense и ошибки

Завершайте ресурс через Resolve. Укажите fallback в Suspense и прочитайте результат в дочернем узле.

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

Проверьте ожидающий, готовый и ошибочный ответ на одной странице.

### Навигация и параметры

Сохраните каждый внешний адрес и значения search params. Для дочернего layout держите область контекста стабильной.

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

Перейдите по ссылке, скопируйте URL и откройте на чистой вкладке.

37 084 звёзд GitHub на 2026-12-04. [Источник показателя](https://github.com/solidjs/solid)

## Сравнение с FFCrate

### Подписки и вычисления

#### `SolidJS`

Solid привязывает эффекты к чтению signals, отслеживая обновления мелкозернисто.

[Документация](https://docs.solidjs.com/concepts/intro-to-reactivity)

#### FFCrate

FFCrate позволяет типизировать снимок и подписку на внешнее состояние, а вычисления держать в memo. Контракт виджета остаётся тем же при переходе из DOM в нативный хост.

[Документация FFCrate](/ru/libraries/hooks/)

### Отложенный контент

#### `SolidJS`

Solid использует ресурсы и Suspense для асинхронно загружаемых частей дерева.

[Документация](https://docs.solidjs.com/reference/components/suspense)

#### FFCrate

В FFCrate Suspense принимает типизированные Resource и Suspension. Создать и разрешить ожидание можно из обычной Rust-логики сцены.

[Документация FFCrate](/ru/libraries/hooks/)

## Исходное поведение

Снимите граф createSignal/createMemo/createResource, Suspense и owner scopes. Отделите браузерные эффекты и обращения к DOM от данных.

## Перенос представления

Перенесите компоненты на JSX через view!. Поставьте границы ComponentScene на уровне обновляемых блоков и явные ключи списка.

## Данные и хост

Назовите состояния быстрого загрузчика и передайте типизированный токен Suspense. Дайте лидам измерение числа рендеров, поскольку стратегия fine-grained другая.

## Сравнение двух версий

Воспроизведите быструю смену параметра ресурса, отмену, fallback и ошибки вложенных границ.

[Документация](https://docs.solidjs.com/concepts/intro-to-reactivity)

## Библиотеки и инструменты

- [Tailwind CSS](/ru/migrate/solidjs/tailwind/index.md)
- [Вкусно](/ru/migrate/solidjs/vite/index.md)
- [Запрос TanStack](/ru/migrate/solidjs/tanstack-query/index.md)
- [Виртуальный TanStack](/ru/migrate/solidjs/tanstack-virtual/index.md)
- [Твердые примитивы](/ru/migrate/solidjs/solid-primitives/index.md)
- [Твердый маршрутизатор](/ru/migrate/solidjs/solid-router/index.md)
