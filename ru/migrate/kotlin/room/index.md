# Комната: FFCrate

Библиотека · Частичное покрытие

## Соответствия API

| В исходном проекте | В FFCrate |
| --- | --- |
| `@Dao, @Query, RoomDatabase` | `db::query, Connection::fetch, Connection::transaction` |
| `Flow<T>, InvalidationTracker, Migration` | снимок хранилища и Migration |

## Как перенести

Сохраните таблицы, индексы, внешние ключи и версии миграций. Перепишите выборки DAO на типизированные запросы ffcrate-db.

### DAO, запросы и схема

Перенесите фильтры из аннотаций в выражения Rust. Укажите nullable-столбцы и сохраните границы транзакций Room.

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

Сравните query fixture и данные после перехода версии.

### Flow, обновление и версии

Подписка на данные нужна после commit, а чтение до подписки должно иметь резервный снимок.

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

Проверьте обновление UI после записи и тишину после rollback.

[Документация к примеру](/ru/libraries/hooks/#api)

## Проверка результата

Сравните результаты двух версий схемы, rollback и обновление списка на коммите.

## Что поддерживается в FFCrate

Аннотации, сгенерированный DAO и автоматический InvalidationTracker не импортируются.

[Документация FFCrate](/ru/api/#ffcrate-db) · [Первоисточник](https://developer.android.com/training/data-storage/room)
