# Kerndaten: FFCrate

SDK · Teilabdeckung

## API-Zuordnung

| Im Originalentwurf | Im FFCrate |
| --- | --- |
| `NSManagedObject, NSManagedObjectID` | Domain ID und Export |
| `NSFetchedResultsController, performBackgroundTask` | ffcrate-db, Transaktion, Snapshot |

## Funktion portieren

Lassen Sie NSManaged ObjectContext seinerseits: Entladen Sie stabile IDs, Felder und Verknüpfungen zwischen Objekten in Formatversionen, entwerfen Sie ein explizites Rust- und Migrationsschema.

### Typen und Objekt-ID

Entladen von Beziehungen und Objekt-IDs durch einen lesbaren Vertrag. Teilen Sie temporäre und permanente IDs.

`versioned_import.rs`

```rust
use std::collections::BTreeMap;

#[derive(Default, Debug, PartialEq, Eq)]
struct Preferences {
    compact: bool,
    limit: u32,
}

fn read_export(fields: &BTreeMap<String, String>) -> Result<Preferences, &'static str> {
    if fields.get("version").map(String::as_str) != Some("1") {
        return Err("unsupported export version");
    }
    Ok(Preferences {
        compact: fields
            .get("compact")
            .ok_or("missing compact")?
            .parse()
            .map_err(|_| "invalid compact flag")?,
        limit: fields
            .get("limit")
            .ok_or("missing limit")?
            .parse()
            .map_err(|_| "invalid page limit")?,
    })
}
```

**Änderungen überprüfen**

Wiederholen Sie den Import mit der gleichen ID ohne Duplikate.

### Kontext, Anfragen und Migrationen

Notieren Sie sich die Änderungen an der Transaktion und veröffentlichen Sie eine separate Überarbeitung der Liste, überprüfen Sie die Regeln für die kaskadierende Löschung und die Pflichtfelder.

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

Überprüfen Sie den Ausfall und das Rollback von Mid-Transaction.

## Ergebnis prüfen

Öffnen Sie eine Kopie der Datenbank, prüfen Sie auf Merge-Konflikte, Backlinks, verwaiste Objekte und die Stornierung von Paketimporten.

## Was FFCrate unterstützt

Die interne SQLite Core Data Datei ist kein öffentliches Modellformat.

[FFCrate-Dokumentation](/de/api/#ffcrate-db) · [Primärquelle](https://developer.apple.com/documentation/coredata)
