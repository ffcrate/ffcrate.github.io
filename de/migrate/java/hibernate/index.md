# Hibernate ORM → FFCrate

Bibliothek · Benötigt einen Adapter

6.493 GitHub-Sterne bei 2026-12-04. [Indikatorquelle](https://github.com/hibernate/hibernate-orm)

## API-Zuordnung

| Im Originalentwurf | Im FFCrate |
| --- | --- |
| `@Entity, Session, mappedBy` | SQL-Schema, DTO und explizite Beziehungen |
| `Lazy proxy, dirty checking, flush` | Expliziter Bild-Download und Transaktion |

## Funktion portieren

Lassen Sie den Serverspeicher hinter dem alten API . Für den Client wählen Sie DTO und nur die notwendigen lokalen Tabellen, umbenannte Abfragen mit offensichtlichen Links und Transaktionen umzuschreiben.

### Entitäten, Kaskaden und Beziehungen

Verschieben Sie die Regeln für ID, Kaskade und orphanRemoval getrennt von SQL. Verwenden Sie keine industrielle Datenbank für Testimporte.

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

Überprüfen Sie, ob der abhängige Datensatz gelöscht und die Integrität eingeschränkt wird.

### Faules Laden und Arbeitseinheit

Designen Sie das gewünschte Beispiel für den Bildschirm im Voraus. Tragen Sie die Aufzeichnung explizit auf und ignorieren Sie veraltete Downloads nach dem Filterwechsel.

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

**Änderungen überprüfen**

Öffnen Sie die Ansicht mit der Beziehung und überprüfen Sie die Anzahl der Anfragen und die Relevanz.

## Ergebnis prüfen

Vergleichen Sie optimistisches Sperren, faules Laden, Kaskaden und Client-Synchronisation während eines Konflikts.

## Was FFCrate unterstützt

FFCrate verfügt nicht über Hibernate-Mappings, ORM-Annotationen oder Persistenzsitzungen.

[FFCrate-Dokumentation](/de/api/#ffcrate-db) · [Primärquelle](https://hibernate.org/orm/documentation/)
