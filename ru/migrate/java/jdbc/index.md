# JDBC → FFCrate

API и стандарты · Нужен адаптер

## Соответствия API

| В исходном проекте | В FFCrate |
| --- | --- |
| `PreparedStatement, ResultSet` | `db::query, Column, Connection::fetch` |
| `DataSource, setAutoCommit, commit` | Connection::transaction или сохранённый сервер |

## Как перенести

Разделите серверный JDBC и локальную SQLite. Оставьте драйвер сервера за API, локальные prepared statements и транзакции перенесите в ffcrate-db.

### Prepared statements и ResultSet

Опишите локальную выборку типами столбцов и параметризованными выражениями. Проверьте декодирование NULL и чисел.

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

Проверьте пустой ResultSet, NULL и строковый параметр с кавычками.

### Auto-commit, транзакции и пул

SQLite подходит для локального файла. Удалённые JDBC базы держите за серверным портом и сохраните семантику транзакции.

**Что проверить**

Имитируйте сбой после первой записи и сверяйте rollback.

## Проверка результата

Проверьте isolation, rollback, null mappings и ошибки параметров. Не выводите DSN с паролем.

## Что поддерживается в FFCrate

ffcrate-db — SQLite, а не универсальная реализация JDBC.

[Документация FFCrate](/ru/api/#ffcrate-db) · [Первоисточник](https://docs.oracle.com/javase/tutorial/jdbc/)
