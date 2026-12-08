# Основные данные FFCrate

SDK · Частичное покрытие

## Соответствия API

| В исходном проекте | В FFCrate |
| --- | --- |
| `NSManagedObject, NSManagedObjectID` | доменные ID и экспорт |
| `NSFetchedResultsController, performBackgroundTask` | ffcrate-db, транзакция, снимок |

## Как перенести

Оставьте NSManagedObjectContext на его очереди. Выгрузите стабильные ID, поля и связи между объектами в версиях формата, спроектируйте явную схему Rust и миграции.

### Типы и object ID

Выгружайте отношения и объектные ID через читаемый контракт. Разведите временные и постоянные ID.

`versioned_import.rs`

```rust
use std::collections::BTreeMap;

#[derive(Default, Debug, PartialEq, Eq)]
struct Preferences {
    compact: bool,
    limit: u32,
}

fn read_export(fields: &BTreeMap<String, String>) -> Result<Preferences, &'static str> {
    if fields.get("version").map(String::as_str) != Some("1") {
        return Err("unsupported export version");
    }
    Ok(Preferences {
        compact: fields
            .get("compact")
            .ok_or("missing compact")?
            .parse()
            .map_err(|_| "invalid compact flag")?,
        limit: fields
            .get("limit")
            .ok_or("missing limit")?
            .parse()
            .map_err(|_| "invalid page limit")?,
    })
}
```

**Что проверить**

Повторите импорт с теми же ID без дублей.

### Context, запросы и миграции

Запишите изменения в транзакции и публикуйте отдельную ревизию списка. Сверьте правила каскадного удаления и обязательность полей.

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

Проверьте сбой в середине транзакции и откат.

## Проверка результата

Откройте копию базы, проверьте merge конфликт, backlinks, orphan-объекты и отмену пакетного импорта.

## Что поддерживается в FFCrate

Внутренний SQLite файл Core Data не является публичным форматом модели.

[Документация FFCrate](/ru/api/#ffcrate-db) · [Первоисточник](https://developer.apple.com/documentation/coredata)
