# Qt SQL → FFCrate

SDK · Teilabdeckung

## API-Zuordnung

| Im Originalentwurf | Im FFCrate |
| --- | --- |
| `QSqlQuery, bindValue, QSqlRecord` | `db::query, Column, Connection::fetch` |
| `QSqlDatabase, transaction, rollback` | Verbindung: Transaktion und Snapshot |

## Funktion portieren

Übertragen Sie SQLite-Befehle an Rust-Parameter und Transaktionen und überlassen Sie QSql-Treiber für die Netzwerkbasis dem Dienst API .

### Anträge und Bindungen

Convert local reads to typed expressions. Keep the remote QSqlDriver behind an API wherever the product requires it.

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

Überprüfen Sie NULL und Unicode in der Spalte.

### Verbindungen und Transaktionen

Geben Sie den Eigentümer der Verbindung und die Lebensdauer an und wenden Sie die Modelländerung erst nach dem Commit an.

**Änderungen überprüfen**

Simulieren Sie den Aufzeichnungsfehler und starten Sie das Sample neu.

## Ergebnis prüfen

Vergleichen Sie null, locale/date, co-reading model und transaction drop errors.

## Was FFCrate unterstützt

ffcrate-db ersetzt nicht die Qt SQL Treiber PostgreSQL/MySQL/ODBC.

[FFCrate-Dokumentation](/de/api/#ffcrate-db) · [Primärquelle](https://doc.qt.io/qt-6/qtsql-index.html)
