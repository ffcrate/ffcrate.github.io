# Kotlin Multiplatform — FFCrate

Разберите общие и платформенные наборы исходников, затем перенесите общий интерфейс и сохраните отдельные системные сервисы.

## Соответствия API

| В исходном проекте | В FFCrate |
| --- | --- |
| `@Composable, expect/actual` | Node и trait с внедрением |
| `stateIn, collectAsState, remember` | `use_sync_external_store, use_state` |
| `commonMain, platform modules, Koin` | `Cargo, Services, trait` |
| `ComponentContext, ChildStack` | NavigationStack и Scope |
| `SQLDelight, Ktor, serialization` | ffcrate-db, порт HTTP, DTO |

## Как перенести

Перенесите один экран на тех же входных данных.

### Shared UI и platform adapters

Передайте заголовок и флаг срочности. Обе строки показывают заголовок и добавляют Urgent при включённом флаге.

```kotlin
import androidx.compose.foundation.layout.Row
import androidx.compose.material3.Text
import androidx.compose.runtime.Composable

@Composable
fun OrderRow(title: String, urgent: Boolean) {
    Row {
        Text(title)
        if (urgent) Text("Urgent")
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

### StateFlow и snapshot

Снимок источника становится входом сцены. Сохраните начальное значение, conflation и правила начала подписки, если от них зависит UI.

`use_sync_external_store.rs`

```rust
use ffcrate::{
    Node, component,
    hooks::{Scope, StoreSignal},
    view,
};
use std::cell::{Cell, RefCell};

thread_local! {
    static REVISION: Cell<u32> = const { Cell::new(0) };
    static LISTENER: RefCell<Option<StoreSignal>> = const { RefCell::new(None) };
}

// A single subscription for this example. Use a listener map for multiple mounts.
#[component]
fn status(cx: &mut Scope<'_>) -> Node {
    let revision = use_sync_external_store(
        (),
        |signal| {
            LISTENER.with_borrow_mut(|listener| *listener = Some(signal));
            Box::new(|| LISTENER.with_borrow_mut(|listener| *listener = None))
        },
        || REVISION.get(),
        || 0,
    );
    let refresh = on_press(|_| {
        REVISION.set(REVISION.get().saturating_add(1));
        LISTENER.with_borrow(|listener| {
            if let Some(signal) = listener {
                signal.notify();
            }
        });
    });
    view! { <Button action={refresh} label={format!("Revision {revision}")} /> }
}
```

**Что проверить**

Обновите значение до и сразу после монтирования и сравните итоговый снимок.

[Документация к примеру](/ru/libraries/hooks/#api)

### Модули и областные привязки

Вынесите общий домен в Rust-библиотеку, реализации — в хосты. Привязка сервиса в области должна переживать столько же, сколько экран или приложение.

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

Подмените один сервис fixture и проверьте, что область соседнего окна не изменилась.

[Документация к примеру](/ru/libraries/hooks/#api)

### Decompose и состояние записей

Передайте каждой записи собственный ключ, зафиксируйте сохранённые значения и отклонение устаревших событий при уничтожении.

`routing.rs`

```rust
use ffcrate::{NavigationStack, Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let window = cx.window();
    let open = on_press(|e| {
        NavigationStack::load(e.model, window, "orders", "/orders/").push(e.model, "/orders/42/");
    });
    let back = on_press(|e| {
        NavigationStack::load(e.model, window, "orders", "/orders/").pop(e.model);
    });
    let stack = NavigationStack::load(cx.model(), window, "orders", "/orders/");
    let detail = stack.can_pop();
    let page = stack.current();
    let (action, caption) = if detail {
        (back, "Back to")
    } else {
        (open, "Open Project Atlas")
    };

    stack.render(|screen| {
        let input = if detail {
            view! { <Spacer/> }
        } else {
            view! { <Input key={screen.key(1)} placeholder="List draft"/> }
        };
        view! {
            <Column gap={8.0}>
                <Text text={page.route()}/>{input}
                <Button key={action} action={action} label={caption}/>
            </Column>
        }
    })
}
```

**Что проверить**

Вернитесь из вложенного маршрута, затем перезапустите хост с восстановленной моделью.

[Документация к примеру](/ru/libraries/routing/)

### SQL и транспорт

Сохраните схему и протокол. Параметры SQL и отображение ошибок HTTP перенесите явно. IOS и Android могут использовать разные транспортные адаптеры.

`sql.rs`

```rust
#[cfg(feature = "db")]
use ffcrate::db::{
    Connection, Error, Migration,
    query::{Column, Table},
};

#[cfg(feature = "db")]
const ORDERS: Table = Table::new("orders");
#[cfg(feature = "db")]
const ID: Column<i64> = ORDERS.column("id");
#[cfg(feature = "db")]
const TITLE: Column<String> = ORDERS.column("title");

#[cfg(feature = "db")]
fn import_order(db: &mut Connection, id: i64, title: &str) -> Result<(), Error> {
    db.migrate(&[Migration {
        version: 1,
        sql: "CREATE TABLE orders (id INTEGER PRIMARY KEY, title TEXT NOT NULL);",
    }])?;
    let update = ORDERS.update(ID.eq(id), [TITLE.set(title)]);
    let insert = ORDERS.insert([ID.set(id), TITLE.set(title)]);
    db.transaction(|db| {
        if db.apply(&update)? == 0 {
            db.apply(&insert)?;
        }
        Ok(())
    })
}

#[cfg(feature = "db")]
fn lookup(db: &mut Connection, id: i64) -> Result<Option<String>, Error> {
    let order_title = ORDERS.query().filter(ID.eq(id)).select(TITLE);
    Ok(db.fetch(&order_title)?.into_iter().next())
}
```

**Что проверить**

Сверьте тесты контракта API и значения после транзакции.

19 513 звёзд GitHub · Compose Multiplatform на 2026-12-04. [Источник показателя](https://github.com/JetBrains/compose-multiplatform)

## Сравнение с FFCrate

### Разделение общего и платформенного

#### `Kotlin Multiplatform`

Kotlin Multiplatform держит общий код в commonMain, а платформенные реализации — в отдельных source sets.

[Документация](https://kotlinlang.org/docs/multiplatform/multiplatform-discover-project.html)

#### FFCrate

FFCrate разделяет доменную модель Rust и хосты через Cargo-пакеты. Одна Scene собирается в native и Web, а системные функции остаются в адаптерах.

[Документация FFCrate](/ru/guides/project-structure/)

### Системные UI-поверхности

#### `Kotlin Multiplatform`

Compose Multiplatform даёт общий декларативный UI и интеграцию со своим платформенным контейнером.

[Документация](https://www.jetbrains.com/compose-multiplatform/)

#### FFCrate

FFCrate Embedded можно подключить к управляемой поверхности постепенно. Владелец передаёт ввод, а Rust-сцена сохраняет идентичность элементов и модель.

[Документация FFCrate](/ru/api/#ffcrate-brownfield)

## Исходное поведение

Снимите матрицу commonMain/actual и платформенные зависимости. Найдите границы Compose Multiplatform, базы, сетевого клиента и экспортируемого XCFramework.

## Перенос представления

Реализуйте одну общую Rust-сцену. Привяжите к мобильным, desktop и веб-целям по необходимости. Правила компоновки Compose проверяйте отдельно на браузерной раскладке.

## Данные и хост

Сохраните существующие данные SQLDelight и URL. Оставьте KMP-бизнес-логику за временным нативным интерфейсом или перенесите модуль с теми же контрактными тестами.

## Сравнение двух версий

Прогоните одну выборку на двух мобильных хостах, проверьте экспорт схем/транзакций и отмену выполнения, а на вебе проверьте CORS и прямые ссылки.

[Документация](https://kotlinlang.org/docs/multiplatform/multiplatform-discover-project.html)

## Библиотеки и инструменты

- [Композиция Multiplatform](/ru/migrate/kotlin-multiplatform/compose-multiplatform/index.md)
- [Клиент Ktor](/ru/migrate/kotlin-multiplatform/ktor/index.md)
- [Kotlin Coroutines / Поток](/ru/migrate/kotlin-multiplatform/kotlin-flow/index.md)
- [катушка](/ru/migrate/kotlin-multiplatform/coil/index.md)
- [Кин](/ru/migrate/kotlin-multiplatform/koin/index.md)
- [SQLDelight](/ru/migrate/kotlin-multiplatform/sqldelight/index.md)
- [разлагать](/ru/migrate/kotlin-multiplatform/decompose/index.md)
- [AndroidX Paging](/ru/migrate/kotlin-multiplatform/android-paging/index.md)
