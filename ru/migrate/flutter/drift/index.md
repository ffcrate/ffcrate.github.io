# Дрифт FFCrate

Библиотека · Частичное покрытие

3 306 звёзд GitHub на 2026-12-04. [Источник показателя](https://github.com/simolus3/drift)

## Соответствия API

| В исходном проекте | В FFCrate |
| --- | --- |
| `Table, schemaVersion, MigrationStrategy` | `Migration, db::query::Table, Column` |
| `watch(), transaction()` | Connection::transaction и snapshot store |

## Как перенести

Перенесите DDL и миграции. Соберите выборки из столбцов и выражений ffcrate-db, а снимки для подписчиков пересчитывайте после коммита.

### Таблицы, типы и migrations

Сохраните порядок миграций. Перенесите условия в типизированные выражения и проверьте nullable и двоичные поля в выборках.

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

Обновите старую базу и сравните row count, типы и ограничения.

### Watch query и транзакции

Отданный UI снимок вычислите после успешного commit. Подпишитесь на ревизию базы или выборки вместо повторного просмотра при каждом кадре.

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

Проверьте, что откат транзакции не продвинул счётчик ревизии.

[Документация к примеру](/ru/libraries/hooks/#api)

## Проверка результата

Проверьте upgrade с двух прошлых схем, конкурентные чтения и получение нового снимка после rollback.

## Что поддерживается в FFCrate

Автоматический реактивный граф запросов и browser database Drift не входят в ffcrate-db.

[Документация FFCrate](/ru/api/#ffcrate-db) · [Первоисточник](https://drift.simonbinder.eu/)
