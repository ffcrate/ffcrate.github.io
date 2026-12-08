# SQLDelight: FFCrate

Bibliothek · Teilabdeckung

6.908 GitHub-Sterne bei 2026-12-04. [Indikatorquelle](https://github.com/sqldelight/sqldelight)

## API-Zuordnung

| Im Originalentwurf | Im FFCrate |
| --- | --- |
| `.sq, SqlDriver, generated queries` | `Migration, db::query, Connection::fetch` |
| `asFlow, mapToList, transaction` | Connection::transaction und StoreSignal |

## Funktion portieren

Verschieben Sie .sq und .sqm zu einer überprüfbaren Liste von Migrationen und Abfragen. Ersetzen Sie die generierte Schnittstelle durch typisierte Rust-Adapter oben auf Connection.

### SQL-Dateien, Treiber und Typen

Keep the schema versions. Move predicates and projections from the SQL files into composable Rust queries.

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

Lesen Sie die Migrationsdatenbank mit den gleichen Zeilen.

### Flow aus SQL und Transaktionen

Schauen Sie sich die Post-Committee-Review an: Übertragen Sie Ihr Lifecycle-Abonnement mit einem Bereinigungsaufruf.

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

Machen Sie Commit und Rollback, unterscheiden Sie sie im UI-Update.

[Referenz zum Beispiel](/de/libraries/hooks/#api)

## Ergebnis prüfen

Führen Sie die DDL auf einer vorhandenen Kopie aus, überprüfen Sie den FOREIGN KEY, Rollback und die Verbraucherbenachrichtigung nach dem Commit.

## Was FFCrate unterstützt

Die Generierung von Code aus SQL und der beobachtete Query-Treiber werden separat implementiert.

[FFCrate-Dokumentation](/de/api/#ffcrate-db) · [Primärquelle](https://cashapp.github.io/sqldelight/)
