# SwiftData - FFCrate

SDK · Частичное покрытие

## Соответствия API

| В исходном проекте | В FFCrate |
| --- | --- |
| `@Model, Schema, ModelContainer` | ffcrate-db и SQL migrations |
| `@Query, ModelContext.save` | транзакция и уведомление StoreSignal |

## Как перенести

Перенесите model graph, relationships, versioned schema и @Query в DTO и адаптер. Соберите нейтральный экспорт из старой версии, импортируйте в ffcrate-db транзакционно.

### Модели, schema и query

Сохраните ID и отношения. Экспорт из исходного контейнера делайте до изменений новой схемы.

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

Сравните количества, связи и даты старого и нового сохранения.

### Контекст, наблюдение и записанные изменения

Снимок обновляйте после commit, а обновления контекста UI отображайте как явное состояние.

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

Вызовите конфликт записи и проверьте согласованность списка.

[Документация к примеру](/ru/libraries/hooks/#api)

## Проверка результата

Проверьте rollback, внешние ключи, форму редактирования и открытие модели с прежними данными.

## Что поддерживается в FFCrate

ORM, @Query и CloudKit sync нужно сохранять или разрабатывать отдельно.

[Документация FFCrate](/ru/api/#ffcrate-db) · [Первоисточник](https://developer.apple.com/documentation/swiftdata)
