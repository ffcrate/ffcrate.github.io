# SwiftData FFCrate

SDK · Teilabdeckung

## API-Zuordnung

| Im Originalentwurf | Im FFCrate |
| --- | --- |
| `@Model, Schema, ModelContainer` | ffcrate-db und SQL Migrationen |
| `@Query, ModelContext.save` | Transaktion und Benachrichtigung von StoreSignal |

## Funktion portieren

Modellgrafik, Beziehungen, versioniertes Schema und @Query zu DTO und Adapter übertragen. Neutralen Export von der älteren Version sammeln, transaktional in ffcrate-db importieren.

### Modelle, Schema und Abfrage

Exportieren Sie aus dem Originalcontainer, bis sich das neue Schema ändert.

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

Vergleichen Sie die Zahlen, Beziehungen und Daten der alten und neuen Erhaltung.

### Kontext, Beobachtung und aufgezeichnete Veränderungen

Aktualisieren Sie das Bild nach dem Commit und zeigen Sie UI-Kontextaktualisierungen als expliziten Zustand an.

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

Rufen Sie einen Datensatzkonflikt auf und überprüfen Sie die Konsistenz der Liste.

[Referenz zum Beispiel](/de/libraries/hooks/#api)

## Ergebnis prüfen

Überprüfen Sie das Rollback, Fremdschlüssel, bearbeiten Sie das Formular und öffnen Sie das Modell mit den vorherigen Daten.

## Was FFCrate unterstützt

ORM, @Query und CloudKit-Sync müssen separat gespeichert oder entwickelt werden.

[FFCrate-Dokumentation](/de/api/#ffcrate-db) · [Primärquelle](https://developer.apple.com/documentation/swiftdata)
