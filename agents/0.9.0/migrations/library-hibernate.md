# Hibernate ORM → FFCrate

Library · Needs an adapter

6,493 GitHub stars at 2026-12-04. [Source of indicator](https://github.com/hibernate/hibernate-orm)

## API mapping

| In the original draft | In the FFCrate |
| --- | --- |
| `@Entity, Session, mappedBy` | SQL schema, DTO and explicit relationships |
| `Lazy proxy, dirty checking, flush` | Explicit image download and transaction |

## Port the feature

Leave the server storage behind the old API. For the client, select DTO and only the necessary local tables, rewrite named queries with obvious links and transactions.

### Entities, cascades and relationships

Move the ID, cascade, and orphanRemoval rules separately from SQL. Don't use an industrial database for trial imports.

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

Check to delete the dependent record and limit integrity.

### Lazy loading and unit of work

Design the desired sample for the screen in advance. Apply the recording explicitly and ignore outdated downloads after changing the filter.

`query_result.rs`

```rust
#[derive(Default)]
struct Query<T> {
    active: u64,
    result: Option<Result<T, String>>,
}

impl<T> Query<T> {
    fn start(&mut self) -> u64 {
        self.active += 1;
        self.active
    }

    fn finish(&mut self, ticket: u64, result: Result<T, String>) -> bool {
        if self.active != ticket {
            return false;
        }
        self.result = Some(result);
        true
    }
}
```

**Check your changes**

Open the view with the relationship and check the number of requests and relevance.

## Verify the result

Compare optimistic locking, lazy loading, cascades, and client synchronization during conflict.

## What FFCrate supports

FFCrate does not have Hibernate mappings, ORM annotations, or persistence session.

[FFCrate documentation](/api/#ffcrate-db) · [Primary source](https://hibernate.org/orm/documentation/)
