# SQLite - FFCrate

Библиотека · Можно перенести

11 240 звёзд GitHub · SQLite mirror на 2026-12-04. [Источник показателя](https://github.com/sqlite/sqlite)

## Соответствия API

| В исходном проекте | В FFCrate |
| --- | --- |
| `sqlite3_prepare, sqlite3_bind` | `db::query, Connection::fetch, Connection::apply` |
| `user_version, BEGIN, COMMIT, ROLLBACK` | Connection::migrate и transaction |

## Как перенести

Проверьте совместимость схемы и user_version. Используйте Connection с параметрами и миграциями. Храните WAL, backup и транзакции согласно требованиям хоста.

### Запросы и параметры

Соберите типизированный запрос из столбцов и условий. Для специальных операторов SQLite используйте Connection::query с Param.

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

Сверьте значения с NULL, кавычками и числами.

### Версия базы и атомарность

Перенесите версии и порядок DDL, снимите эталон схемы из текущей базы. Обновляйте модель только после commit.

**Что проверить**

Воспроизведите прерывание миграции и повтор.

## Проверка результата

Прогоните миграции по копии, проверьте commit, rollback, busy и сохранение файлов при обновлении.

## Что поддерживается в FFCrate

Флаги и версии SQLite, поддержка расширений и браузерные варианты зависят от хоста.

[Документация FFCrate](/ru/api/#ffcrate-db) · [Первоисточник](https://www.sqlite.org/docs.html)
