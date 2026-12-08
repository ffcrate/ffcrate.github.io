# JDBC → FFCrate

APIs and Standards Need an Adapter

## API mapping

| In the original draft | In the FFCrate |
| --- | --- |
| `PreparedStatement, ResultSet` | `db::query, Column, Connection::fetch` |
| `DataSource, setAutoCommit, commit` | Connection::transaction or saved server |

## Port the feature

Separate server JDBC and local SQLite. Leave the server driver behind the API, local prepared statements and transactions move to ffcrate-db.

### Prepared statements and ResultSet

Describe local reads with typed columns and bound expressions. Verify NULL and numeric decoding.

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

Check out the empty ResultSet, NULL and string parameter with quotation marks.

### Auto-commit, transactions and pooling

SQLite is suitable for a local file. Keep the remote JDBC databases behind the server port and save the transaction semantics.

**Check your changes**

Simulate the failure after the first recording and check the rollback.

## Verify the result

Check isolation, rollback, null mappings and setting errors. Do not output the DSN with a password.

## What FFCrate supports

ffcrate-db is SQLite, not a universal implementation of JDBC.

[FFCrate documentation](/api/#ffcrate-db) · [Primary source](https://docs.oracle.com/javase/tutorial/jdbc/)
