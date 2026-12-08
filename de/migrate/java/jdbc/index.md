# JDBC FFCrate

APIs und Standards benötigen einen Adapter

## API-Zuordnung

| Im Originalentwurf | Im FFCrate |
| --- | --- |
| `PreparedStatement, ResultSet` | `db::query, Column, Connection::fetch` |
| `DataSource, setAutoCommit, commit` | Connection::transaction oder gespeicherter Server |

## Funktion portieren

Separate Server JDBC und lokale SQLite. Lassen Sie den Servertreiber hinter dem API, lokale vorbereitete Anweisungen und Transaktionen werden zu ffcrate-db verschoben.

### Vorbereitete Statements und ResultSet

Describe local reads with typed columns and bound expressions. Verify NULL and numeric decoding.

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

Überprüfen Sie die leeren Parameter ResultSet, NULL und String mit Anführungszeichen.

### Auto-Commit, Transaktionen und Pooling

SQLite eignet sich für eine lokale Datei.Behalten Sie die entfernten JDBC-Datenbanken hinter dem Server-Port und speichern Sie die Transaktionssemantik.

**Änderungen überprüfen**

Simulieren Sie den Fehler nach der ersten Aufzeichnung und überprüfen Sie das Rollback.

## Ergebnis prüfen

Überprüfen Sie Isolation, Rollback, Null-Mappings und Einstellungsfehler, geben Sie das DSN nicht mit einem Passwort aus.

## Was FFCrate unterstützt

ffcrate-db ist SQLite, keine universelle Implementierung von JDBC.

[FFCrate-Dokumentation](/de/api/#ffcrate-db) · [Primärquelle](https://docs.oracle.com/javase/tutorial/jdbc/)
