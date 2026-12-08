# Экспо SQLite FFCrate

Библиотека · Частичное покрытие

3 325 590 загрузок npm · expo-sqlite за 2026-11-26 – 2026-12-02. [Источник показателя](https://api.npmjs.org/downloads/point/2026-11-26:2026-12-02/expo-sqlite)

## Соответствия API

| В исходном проекте | В FFCrate |
| --- | --- |
| `openDatabaseAsync, getAllAsync` | `Migration, db::query, Connection::fetch` |
| `withTransactionAsync, change listener` | `Connection::transaction, StoreSignal` |

## Как перенести

Проверьте путь к файлу и user_version. Перенесите схему в миграции ffcrate-db, а выборки соберите из типизированных выражений.

### Схема и типизированные запросы

Перенесите версии схемы в миграции. Объявите типы столбцов и соберите запрос из фильтра и выборки.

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

Вставьте название с кавычками и прочитайте его целиком.

### Транзакции и реакция на запись

Уведомляйте view после успешного commit. Для вложенных обновлений определите порядок записи и повторов.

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

Сымитируйте ошибку на второй записи, проверьте rollback.

[Документация к примеру](/ru/libraries/hooks/#api)

## Проверка результата

Прогоните обновление на копии базы с WAL, rollback, bound parameters и холодный старт.

## Что поддерживается в FFCrate

Браузерный SQL backend не эквивалентен нативным SQLite адаптерам. Отдельно решите web persistence.

[Документация FFCrate](/ru/api/#ffcrate-db) · [Первоисточник](https://docs.expo.dev/versions/latest/sdk/sqlite/)
