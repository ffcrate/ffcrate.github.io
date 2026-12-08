# Котлин / Android → FFCrate

Перенесите экран Compose, сохранив владельца поднятого состояния. Проверьте Android Back и ввод через IME.

## Примеры переноса

- [Счётчик выпитой воды](/ru/migrate/kotlin/water-counter/index.md)

## Соответствия API

| В исходном проекте | В FFCrate |
| --- | --- |
| `@Composable, Modifier, LazyColumn` | View, команды Node, виртуальный список |
| `rememberSaveable, StateFlow, ViewModel` | use_state и внешний снимок |
| `LaunchedEffect, CoroutineScope, collectLatest` | use_effect, Worklet, отмена |
| `NavController, SavedStateHandle, Intent` | NavigationStack, DeepLinks, модель записи |
| `ActivityResult, AndroidManifest, lifecycle` | `Request, Reply, BuildProperties` |
| `@Dao, RoomDatabase, Migration` | ffcrate-db и типизированный SQL |

## Как перенести

Перенесите один экран на тех же входных данных.

### Composable и модификаторы

Передайте один короткий список записей с id и title. Если API принимает ключ, используйте ID записи.

```kotlin
import androidx.compose.foundation.layout.Column
import androidx.compose.material3.Text
import androidx.compose.runtime.Composable
import androidx.compose.runtime.key

data class Order(val id: Long, val title: String)

@Composable
fun Orders(orders: List<Order>) {
    Column { orders.forEach { order -> key(order.id) { Text(order.title) } } }
}
```

`order_rows.rs`

```rust
use ffcrate::{Node, view};

fn orders(rows: &[(u64, &str)]) -> Node {
    let rows = rows
        .iter()
        .map(|&(id, title)| view! { <Text key={id} text={title}/> });
    view! { <View>{rows}</View> }
}
```

**Что проверить**

Переставьте две записи с одним заголовком и проверьте, что их ключи остаются разными.

### remember и ViewModel

Временный черновик положите в Scope. Данные, переживающие recreation Activity, восстанавливайте из внешнего источника.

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

Поверните экран и восстановите Activity отдельно от смены маршрута.

[Документация к примеру](/ru/libraries/hooks/#api)

### LaunchedEffect и coroutines

Отделите результат операции от жизненного цикла хоста. Пусть идентификатор запуска и сообщения прогресса принадлежат конкретной области.

`worklets.rs`

```rust
use ffcrate::{ActionKind, Node, component, hooks::Scope, view};

// Register the worker implementation under this ID in the host.
const PROGRAM: u64 = 39_202;

#[component]
fn calculate(cx: &mut Scope<'_>) -> Node {
    let status = use_state(|| "Idle".to_owned());
    let worker = use_worklet(PROGRAM);
    let run = on_press(|event| {
        status.set(event, "Running".to_owned());
        worker.spawn(event);
        worker.run(event, "48");
    });
    let cancel = on_press(|event| worker.cancel(event));
    cx.on_worklet(&worker, |event| match event.action.kind {
        ActionKind::WorkletProgress
        | ActionKind::WorkletSucceeded
        | ActionKind::WorkletFailed => status.set(event, event.action.value.clone()),
        ActionKind::WorkletCancelled => status.set(event, "Cancelled".to_owned()),
        _ => {}
    });
    view! {
        <View class="gap-2">
            <Text text={status.get()} />
            <Row class="gap-2">
                <Button action={run} label="Calculate" />
                <Button action={cancel} label="Cancel" />
            </Row>
        </View>
    }
}
```

**Что проверить**

Уйдите с экрана и убедитесь, что поздний результат не заменил новый.

[Документация к примеру](/ru/libraries/hooks/#api)

### NavHost, Intent и Back

Перенесите параметры и сохранённое состояние записи. Android Intent направляйте в типизированный разбор ссылки и текущую сцену.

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

Проверьте Back с клавиатурой, обычный выход и cold launch.

[Документация к примеру](/ru/libraries/routing/)

### Разрешения и жизненный цикл

Сведите manifest и host operation в один сценарий разрешения. Укажите обработку disabled/denied/unsupported и возврата приложения.

`system_capability.rs`

```rust
use ffcrate::system::{Operation, Reply, Request, Status};

fn capabilities(action_id: u64) -> Request {
    Request::capabilities(action_id)
}

fn result(encoded: &str, operation: Operation) -> Result<bool, String> {
    let reply = Reply::decode(encoded).ok_or("Invalid host reply")?;
    if reply.status != Status::Ready {
        return Err(reply
            .message()
            .unwrap_or("Operation unavailable")
            .to_owned());
    }
    Ok(reply.supports(operation))
}
```

**Что проверить**

На первом запуске отклоните разрешение, затем включите его через настройки.

### Room и сохранённые версии

Возьмите выгрузку старой схемы и перенесите запросы DAO с параметрами. Явно задайте момент уведомления наблюдателей после commit.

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

Проверьте обновление производственной копии с предыдущей версией.

23 598 звёзд GitHub · Jetpack Compose samples на 2026-12-04. [Источник показателя](https://github.com/android/compose-samples)

## Сравнение с FFCrate

### Размеры, компоненты и состояние

#### `Kotlin / Android`

Jetpack Compose использует composables, Modifier и данные состояния Android-приложения.

[Документация](https://developer.android.com/compose)

#### FFCrate

FFCrate собирает View и Node через Rust-функции и применяет их к общей модели для Android, iOS, desktop и Web. Состояние экрана и изменение размера держатся в одной сцене.

[Документация FFCrate](/ru/libraries/layout/)

### Системные задачи

#### `Kotlin / Android`

AndroidX WorkManager обслуживает отложенную работу с системными ограничениями.

[Документация](https://developer.android.com/develop/background-work/background-tasks/persistent)

#### FFCrate

FFCrate отделяет работу процесса от планируемых задач ОС. Сцена может получать результаты через типизированные сообщения, сохраняя окно отдельно от менеджера задач.

[Документация FFCrate](/ru/libraries/worklets/)

## Исходное поведение

Выберите Activity/Fragment с состоянием и room-файлом. Снимите back stack, savedInstanceState, window insets и действия WorkManager.

## Перенос представления

Замените composable или XML на Node и хуки, rememberSaveable — явным снимком, NavHost — NavigationStack и типизированным маршрутом. Android Activity оставляет lifecycle, back и разрешения.

## Данные и хост

Flow, Room и WorkManager перенесите независимыми шагами через типизированные события, SQLite и задачи ОС. Разрешения и intent filters держите рядом с Android-обвязкой.

## Сравнение двух версий

Проверьте повороты, холодный старт через Intent, IME, process death, получение фонового задания и TalkBack на Android.

[Документация](https://developer.android.com/compose)

## Библиотеки и инструменты

- [Обновление / OkHttp](/ru/migrate/kotlin/retrofit/index.md)
- [Кинжал / Hilt](/ru/migrate/kotlin/hilt/index.md)
- [Клиент Ktor](/ru/migrate/kotlin/ktor/index.md)
- [Kotlin Coroutines / Поток](/ru/migrate/kotlin/kotlin-flow/index.md)
- [катушка](/ru/migrate/kotlin/coil/index.md)
- [AndroidX Media3](/ru/migrate/kotlin/media3/index.md)
- [AndroidX Навигация](/ru/migrate/kotlin/jetpack-navigation/index.md)
- [AndroidX Paging](/ru/migrate/kotlin/android-paging/index.md)
- [Jetpack Compose](/ru/migrate/kotlin/jetpack-compose/index.md)
- [Комната](/ru/migrate/kotlin/room/index.md)
- [WorkManager](/ru/migrate/kotlin/workmanager/index.md)
