# sqlite-net-pcl → FFCrate

Library · Partial coverage

4,453 GitHub stars at 2026-12-04. [Source of indicator](https://github.com/praeclarum/sqlite-net)

## API mapping

| In the original draft | In the FFCrate |
| --- | --- |
| `Table, PrimaryKey, SQLiteConnection` | `db::query::Table, Column, Connection::fetch` |
| `SQLiteAsyncConnection, RunInTransactionAsync` | background owner of DB and transactions |

## Port the feature

Read the diagram in the source database and highlight explicit queries and migrations for Rust. Record the serialization of dates, nullable fields and keys.

### Attributes, records and requests

Declare columns using the existing schema. Compose reads from expressions and execute writes with Connection::apply.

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

Compare keys and records in a copy of the database.

### Asynchronous requests and transactions

The owner of the connection performs a heavy I/O outside the UI, publishes a picture after commit. Serialize the recording where it is required.

`worklets.rs`

```rust
use ffcrate::{ActionKind, Node, component, hooks::Scope, view};

// Register the worker implementation under this ID in the host.
const PROGRAM: u64 = 39_202;

#[component]
fn calculate(cx: &mut Scope<'_>) -> Node {
    let status = use_state(|| "Idle".to_owned());
    let worker = use_worklet(PROGRAM);
    let run = on_press(|event| {
        status.set(event, "Running".to_owned());
        worker.spawn(event);
        worker.run(event, "48");
    });
    let cancel = on_press(|event| worker.cancel(event));
    cx.on_worklet(&worker, |event| match event.action.kind {
        ActionKind::WorkletProgress
        | ActionKind::WorkletSucceeded
        | ActionKind::WorkletFailed => status.set(event, event.action.value.clone()),
        ActionKind::WorkletCancelled => status.set(event, "Cancelled".to_owned()),
        _ => {}
    });
    view! {
        <View class="gap-2">
            <Text text={status.get()} />
            <Row class="gap-2">
                <Button action={run} label="Calculate" />
                <Button action={cancel} label="Cancel" />
            </Row>
        </View>
    }
}
```

**Check your changes**

Simulate a recording error in two consecutive operations.

[Example reference](/libraries/hooks/#api)

## Verify the result

Run the update to a copy of the user base, compare the results of queries and check the rollback.

## What FFCrate supports

Automatic generation of ORM requests and collection notifications is transferred to your repository layer.

[FFCrate documentation](/api/#ffcrate-db) · [Primary source](https://github.com/praeclarum/sqlite-net)
