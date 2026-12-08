# SQLite → FFCrate

Bibliothek · Kann umgezogen werden

11.240 GitHub · SQLite Spiegelsterne bei 2026-12-04. [Indikatorquelle](https://github.com/sqlite/sqlite)

## API-Zuordnung

| Im Originalentwurf | Im FFCrate |
| --- | --- |
| `sqlite3_prepare, sqlite3_bind` | `db::query, Connection::fetch, Connection::apply` |
| `user_version, BEGIN, COMMIT, ROLLBACK` | Verbindung: :Migrate und Transaktion |

## Funktion portieren

Prüfen Sie die Kompatibilität von Schema und user_version. Verwenden Sie die Verbindung mit Einstellungen und Migrationen. Speichern Sie WAL, Backup und Transaktionen gemäß den Hostanforderungen.

### Anforderungen und Parameter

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

**Änderungen überprüfen**

Kontrastwerte mit NULL, Anführungszeichen und Zahlen.

### Basisversion und Atomizität

Verschieben Sie die DDL-Versionen und bestellen Sie die Reihenfolge, entfernen Sie die Schemareferenz aus der aktuellen Datenbank.

**Änderungen überprüfen**

Wiederholen Sie die Migrationsunterbrechung und wiederholen Sie.

## Ergebnis prüfen

Führen Sie eine Kopiermigration aus, überprüfen Sie Commit, Rollback, Besetzt und speichern Sie Dateien, wenn Sie aktualisieren.

## Was FFCrate unterstützt

SQLite-Flags und -Versionen, Erweiterungsunterstützung und Browseroptionen hängen vom Host ab.

[FFCrate-Dokumentation](/de/api/#ffcrate-db) · [Primärquelle](https://www.sqlite.org/docs.html)
