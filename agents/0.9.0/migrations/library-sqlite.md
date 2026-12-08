# SQLite → FFCrate

Library · Can be moved

11,240 GitHub · SQLite mirror stars at 2026-12-04. [Source of indicator](https://github.com/sqlite/sqlite)

## API mapping

| In the original draft | In the FFCrate |
| --- | --- |
| `sqlite3_prepare, sqlite3_bind` | `db::query, Connection::fetch, Connection::apply` |
| `user_version, BEGIN, COMMIT, ROLLBACK` | Connection: :migrate and transaction |

## Port the feature

Check schema and user_version compatibility. Use Connection with settings and migrations. Store WAL, backup, and transactions according to host requirements.

### Requests and parameters

Build typed queries from columns and predicates. Use Connection::query with Param for specialized SQLite statements.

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

Contrast values with NULL, quotation marks and numbers.

### Base version and atomicity

Move the DDL versions and order, remove the schema reference from the current database. Update the model only after commit.

**Check your changes**

Repeat the migration interruption and repeat.

## Verify the result

Run a copy migration, check commit, rollback, busy, and save files when you update.

## What FFCrate supports

SQLite flags and versions, extension support, and browser options depend on the host.

[FFCrate documentation](/api/#ffcrate-db) · [Primary source](https://www.sqlite.org/docs.html)
