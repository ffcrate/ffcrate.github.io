# Qt SQL — FFCrate

SDK · Частичное покрытие

## Соответствия API

| В исходном проекте | В FFCrate |
| --- | --- |
| `QSqlQuery, bindValue, QSqlRecord` | `db::query, Column, Connection::fetch` |
| `QSqlDatabase, transaction, rollback` | Connection::transaction и snapshot |

## Как перенести

SQLite команды перенесите на Rust параметры и транзакции, а QSql drivers для сетевой базы оставьте сервисному API. Согласуйте thread affinity и границы transaction.

### Запросы и bindings

Перенесите локальную выборку в типизированные выражения. Сохраните удалённый QSqlDriver за API там, где он нужен продукту.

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

Проверьте NULL и Unicode в колонке.

### Соединения и транзакции

Определите владельца соединения и срок жизни. Применяйте изменение модели только после commit.

**Что проверить**

Сымитируйте ошибку записи и перезагрузите выборку.

## Проверка результата

Сверьте null, locale/date, модель совместного чтения и ошибки при падении транзакции.

## Что поддерживается в FFCrate

ffcrate-db не заменяет Qt SQL драйверы PostgreSQL/MySQL/ODBC.

[Документация FFCrate](/ru/api/#ffcrate-db) · [Первоисточник](https://doc.qt.io/qt-6/qtsql-index.html)
