# sqlite-net-pcl → FFCrate

Bibliothek · Teilabdeckung

4.453 GitHub-Sterne bei 2026-12-04. [Indikatorquelle](https://github.com/praeclarum/sqlite-net)

## API-Zuordnung

| Im Originalentwurf | Im FFCrate |
| --- | --- |
| `Table, PrimaryKey, SQLiteConnection` | `db::query::Table, Column, Connection::fetch` |
| `SQLiteAsyncConnection, RunInTransactionAsync` | Hintergrundbesitzer der DB und Transaktionen |

## Funktion portieren

Lesen Sie das Diagramm in der Quelldatenbank und markieren Sie explizite Abfragen und Migrationen für Rust . Zeichnen Sie die Serialisierung von Datumsangaben, ungültigen Feldern und Schlüsseln auf.

### Attribute, Aufzeichnungen und Anforderungen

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

**Änderungen überprüfen**

Vergleichen Sie Schlüssel und Datensätze in einer Kopie der Datenbank.

### Asynchrone Anfragen und Transaktionen

Der Besitzer der Verbindung führt eine schwere I/O außerhalb der Benutzeroberfläche durch, veröffentlicht ein Bild nach dem Commit.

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

**Änderungen überprüfen**

Simulieren Sie einen Aufzeichnungsfehler in zwei aufeinanderfolgenden Operationen.

[Referenz zum Beispiel](/de/libraries/hooks/#api)

## Ergebnis prüfen

Führen Sie das Update auf eine Kopie der Benutzerbasis aus, vergleichen Sie die Ergebnisse von Abfragen und überprüfen Sie das Rollback.

## Was FFCrate unterstützt

Die automatische Generierung von ORM-Anfragen und Sammelbenachrichtigungen wird auf Ihre Repository-Ebene übertragen.

[FFCrate-Dokumentation](/de/api/#ffcrate-db) · [Primärquelle](https://github.com/praeclarum/sqlite-net)
