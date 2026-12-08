# Диоксус FFCrate

Перенесите компонент RSX в JSX на Rust. Разберите отдельно сигналы, сопоставление маршрутов и серверные функции.

## Соответствия API

| В исходном проекте | В FFCrate |
| --- | --- |
| `rsx!, Element, Props` | `view!, Node` |
| `Signal, use_signal, use_future` | `use_state, Worklet, Resource` |
| `Routable, Navigator, Outlet` | `file_routes!, render_layouts, NavigationStack` |
| `#[server]` | `Services, Scene::view` |
| `WebView, desktop menus` | `WindowSpec, Scene, AccessibleRole` |

## Как перенести

Перенесите один экран на тех же входных данных.

### От RSX к JSX в Rust

Передайте заголовок и флаг срочности. Обе строки показывают заголовок и добавляют Urgent при включённом флаге.

```rust
use dioxus::prelude::*;

#[component]
fn OrderRow(title: String, urgent: bool) -> Element {
    rsx! {
        div {
            span { "{title}" }
            if urgent { span { "Urgent" } }
        }
    }
}
```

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

Переключите флаг и проверьте, что ключ самой строки сохраняется.

### Сигналы, эффекты и запросы

Меняйте `State` в обработчике через `HookEvent`. Запускайте фоновую работу из обработчика или эффекта монтирования. Передавайте результат экрану, который его запросил.

`use_state.rs`

```rust
use ffcrate::{Node, component, view};

#[component]
fn counter() -> Node {
    let count = use_state(|| 0_u32);
    let add = on_press(|event| {
        count.update(event, |value| value.saturating_add(1));
    });
    view! { <Button action={add} label={format!("Count {}", count.get())} /> }
}
```

**Что проверить**

Вызовите несколько изменений подряд. Покиньте экран до ответа и убедитесь, что ответ не изменил другой экран.

[Документация к примеру](/ru/libraries/hooks/#api)

### Типизированные параметры маршрута и layout

Сохраните пути. Найдите маршрут через `recognize` и преобразуйте его параметры в типы Rust перед открытием экрана. Воссоздайте вложенные layout и храните состояние визита в стеке.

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

Откройте маршрут с правильным ID, затем неизвестный путь. Вернитесь назад и проверьте вложенную раскладку и черновик.

### Серверные функции и SSR

Оставьте серверную логику за HTTP-интерфейсом. Подключите к сцене сервис с реализациями для SSR, запросов браузера и тестов.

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

Сравните ответ при успехе и ошибке сервера на обоих клиентах. Откройте страницу с отключённым Wasm и проверьте исходный HTML.

[Документация к примеру](/ru/libraries/hooks/#api)

### Окна и нативный настольный рендеринг

Перечислите экраны, которые зависят от HTML или CSS в WebView. Соберите их из узлов FFCrate. Настройте нативное окно через `WindowSpec`, а роли доступности укажите на узлах.

`desktop.rs`

```rust
use ffcrate::{GlobalId, Node, WindowSpec, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let presented = use_state(|| false);
    let toggle = on_press(|e| presented.update(e, |value| !value));
    let spec = WindowSpec::new("Project inspector", "inspector", 520, 370).custom_chrome(true);

    let window = if *presented.get() {
        view! {
            <Dialog id={GlobalId::new(36)} title={spec.title} on_dismiss={toggle}>
                <Text text={format!("{} × {} · /{}", spec.width, spec.height, spec.route)}/>
            </Dialog>
        }
    } else {
        view! { <Spacer/> }
    };
    view! {
        <Column gap={9.0}>
            <Text text="Secondary window route: inspector" wrap={true}/>
            <Button key={toggle} action={toggle} label="Show window"/>
            {window}
        </Column>
    }
}
```

**Что проверить**

Проверьте изменение размера окна, фокус и масштаб экрана на macOS и Windows.

[Документация к примеру](/ru/libraries/desktop/)

40 016 звёзд GitHub на 2026-12-04. [Источник показателя](https://github.com/DioxusLabs/dioxus)

## Сравнение с FFCrate

### Rust-разметка

#### `Dioxus`

Dioxus описывает дерево компонентов через RSX, а реактивное состояние — через сигналы. В full-stack режиме доступны серверные функции Rust.

[Документация](https://dioxuslabs.com/learn/0.7/)

#### FFCrate

FFCrate использует JSX в view! для построения Node. Scene задаёт методы отрисовки и обновления явно, а ComponentScene запускает функциональный компонент с хуками.

[Документация FFCrate](/ru/libraries/macros/)

### Нативное окно

#### `Dioxus`

Dioxus Desktop строит desktop UI через веб-рендеринг в системном WebView.

[Документация](https://dioxuslabs.com/learn/0.7/guides/platforms/desktop/)

#### FFCrate

FFCrate добавляет свой нативный Canvas-хост, окно и команды ОС. Браузерный DOM остаётся самостоятельным хостом того же дерева.

[Документация FFCrate](/ru/libraries/desktop/)

## Исходное поведение

Сравните изменяемые signals, read-on-render, coroutine, Document APIs и серверные функции. Соберите карту вызовов Dioxus router.

## Перенос представления

Перепишите RSX в view! или Node. Состояние отдайте сцене или хукам FFCrate, для связанного списка назначьте ключи по данным.

## Данные и хост

Отделите server functions от client API. Оставьте общий Rust-домен. Настройте пакет для фактического FFCrate хоста и проверьте системные модули.

## Сравнение двух версий

Сверьте файл-вложенность маршрутов, хранение фокуса после перемещения узла, первый SSR-кадр и число удалённых вызовов.

[Документация](https://dioxuslabs.com/learn/0.7/)

## Библиотеки и инструменты

- [Команды Таури / WebView](/ru/migrate/dioxus/tauri/index.md)
- [драматург](/ru/migrate/dioxus/playwright/index.md)
- [вгпу](/ru/migrate/dioxus/wgpu/index.md)
- [Диокс Фуллстэк](/ru/migrate/dioxus/dioxus-fullstack/index.md)
- [Маршрутизатор Dioxus](/ru/migrate/dioxus/dioxus-router/index.md)
