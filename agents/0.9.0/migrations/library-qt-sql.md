# Qt SQL → FFCrate

SDK · Partial coverage

## API mapping

| In the original draft | In the FFCrate |
| --- | --- |
| `QSqlQuery, bindValue, QSqlRecord` | `db::query, Column, Connection::fetch` |
| `QSqlDatabase, transaction, rollback` | Connection: Transaction and snapshot |

## Port the feature

Transfer SQLite commands to Rust parameters and transactions, and leave QSql drivers for the network base to the service API.

### Requests and bindings

Convert local reads to typed expressions. Keep the remote QSqlDriver behind an API wherever the product requires it.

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

**Check your changes**

Check NULL and Unicode in the column.

### Connections and transactions

Identify the owner of the connection and the lifespan. Apply the change of model only after commit.

**Check your changes**

Simulate the recording error and restart the sample.

## Verify the result

Compare null, locale/date, co-reading model, and transaction drop errors.

## What FFCrate supports

ffcrate-db does not replace the Qt SQL drivers PostgreSQL/MySQL/ODBC.

[FFCrate documentation](/api/#ffcrate-db) · [Primary source](https://doc.qt.io/qt-6/qtsql-index.html)
