# SQLDelight — FFCrate

Библиотека · Частичное покрытие

6 908 звёзд GitHub на 2026-12-04. [Источник показателя](https://github.com/sqldelight/sqldelight)

## Соответствия API

| В исходном проекте | В FFCrate |
| --- | --- |
| `.sq, SqlDriver, generated queries` | `Migration, db::query, Connection::fetch` |
| `asFlow, mapToList, transaction` | Connection::transaction и StoreSignal |

## Как перенести

Перенесите .sq и .sqm в проверяемый список миграций и запросов. Замените сгенерированный интерфейс типизированными Rust-адаптерами поверх Connection.

### SQL файлы, driver и типы

Сохраните версии схемы. Перенесите условия и выбранные столбцы из файлов SQL в составные запросы Rust.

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

Прочитайте мигрированную базу с теми же строками.

### Flow из SQL и транзакции

Смотрите на ревизию результата после коммита. Перенесите подписку под lifecycle одним вызовом очистки.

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

Сделайте commit и rollback, отличите их в обновлении UI.

[Документация к примеру](/ru/libraries/hooks/#api)

## Проверка результата

Прогоните DDL на существующей копии, проверьте FOREIGN KEY, rollback и уведомление потребителей после коммита.

## Что поддерживается в FFCrate

Генерация кода из SQL и наблюдаемые Query driver реализуются отдельно.

[Документация FFCrate](/ru/api/#ffcrate-db) · [Первоисточник](https://cashapp.github.io/sqldelight/)
