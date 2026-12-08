# Drift → FFCrate

Bibliothek · Teilabdeckung

3.306 GitHub-Sterne bei 2026-12-04. [Indikatorquelle](https://github.com/simolus3/drift)

## API-Zuordnung

| Im Originalentwurf | Im FFCrate |
| --- | --- |
| `Table, schemaVersion, MigrationStrategy` | `Migration, db::query::Table, Column` |
| `watch(), transaction()` | Verbindung: Transaktion und Snapshot Store |

## Funktion portieren

Carry over the DDL and migrations. Compose reads from ffcrate-db columns and expressions, then update subscriber snapshots after commit.

### Tabellen, Typen und Migrationen

Keep the migration order. Convert conditions to typed expressions and verify nullable and binary fields in results.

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

**Änderungen überprüfen**

Aktualisieren Sie die alte Datenbank und vergleichen Sie Zeilenanzahl, Typen und Einschränkungen.

### Watch Query und Transaktionen

Berechnen Sie Ihr UI-Image nach einem erfolgreichen Commit und abonnieren Sie eine Datenbank- oder Beispielüberprüfung, anstatt jedes Frame erneut zu besuchen.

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

**Änderungen überprüfen**

Prüfen Sie, ob das Rollback der Transaktion den Audit-Zähler nicht vorangebracht hat.

[Referenz zum Beispiel](/de/libraries/hooks/#api)

## Ergebnis prüfen

Überprüfen Sie das Upgrade von zwei früheren Schemata, Wettbewerbsmessungen und erhalten Sie nach dem Rollback einen neuen Snapshot.

## Was FFCrate unterstützt

Der automatische reaktive Abfragegraph und die Browserdatenbank Drift sind nicht in ffcrate-db enthalten.

[FFCrate-Dokumentation](/de/api/#ffcrate-db) · [Primärquelle](https://drift.simonbinder.eu/)
