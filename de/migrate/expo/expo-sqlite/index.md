# Expo SQLite → FFCrate

Bibliothek · Teilabdeckung

3.325.590 npm · expo-sqlite Downloads für 2026-11-26 – 2026-12-02. [Indikatorquelle](https://api.npmjs.org/downloads/point/2026-11-26:2026-12-02/expo-sqlite)

## API-Zuordnung

| Im Originalentwurf | Im FFCrate |
| --- | --- |
| `openDatabaseAsync, getAllAsync` | `Migration, db::query, Connection::fetch` |
| `withTransactionAsync, change listener` | `Connection::transaction, StoreSignal` |

## Funktion portieren

Verify the file path and user_version. Move the schema into ffcrate-db migrations and compose reads from typed expressions.

### Schema and typed queries

Move the schema versions into migrations. Declare the column types and compose a query from its filter and projection.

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

Legen Sie den Titel mit Anführungszeichen ein und lesen Sie ihn vollständig.

### Transaktionen und Reaktionen auf die Aufzeichnung

Bei eingebetteten Updates die Reihenfolge des Schreibens und Wiederholens festlegen.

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

Simulieren Sie den Fehler beim zweiten Eintrag, überprüfen Sie das Rollback.

[Referenz zum Beispiel](/de/libraries/hooks/#api)

## Ergebnis prüfen

Führen Sie das Update auf Kopien der Basis mit WAL, Rollback, gebundenen Parametern und Kaltstart aus.

## Was FFCrate unterstützt

Browser SQL Backend ist nicht äquivalent zu nativen SQLite Adaptern.

[FFCrate-Dokumentation](/de/api/#ffcrate-db) · [Primärquelle](https://docs.expo.dev/versions/latest/sdk/sqlite/)
