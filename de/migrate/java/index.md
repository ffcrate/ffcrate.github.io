# Java / JVM → FFCrate

Ersetze eine Swing-Ansicht mit ihrem bisherigen Modell und halte lange Arbeit vom Event Dispatch Thread fern.

## API-Zuordnung

| Im Originalentwurf | Im FFCrate |
| --- | --- |
| `Awt EventQueue, Swing JFrame, JavaFX Stage` | WindowSpec, Scene, Fensterbefehle |
| `ActionListener, ObservableValue` | `Action, Model, HookEvent` |
| `TableModel, TableView, RowSorter` | ffcrate-table, stabile Aufzeichnung |
| `JDBC, Hibernate, Bean Validation` | Service-Port, ffcrate-db, überprüfbare Typen |
| `SwingWorker, Task<V>, Executor` | Worklet, Nachrichten und Absage |

## Funktion portieren

Verschieben Sie einen Bildschirm zu den gleichen Eingabedaten.

### Windows, Panels und Streams

Übersetzen Sie das Fenster und die verschachtelten Panels separat. Rust Computer.

`desktop.rs`

```rust
use ffcrate::{GlobalId, Node, WindowSpec, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let presented = use_state(|| false);
    let toggle = on_press(|e| presented.update(e, |value| !value));
    let spec = WindowSpec::new("Project inspector", "inspector", 520, 370).custom_chrome(true);

    let window = if *presented.get() {
        view! {
            <Dialog id={GlobalId::new(36)} title={spec.title} on_dismiss={toggle}>
                <Text text={format!("{} × {} · /{}", spec.width, spec.height, spec.route)}/>
            </Dialog>
        }
    } else {
        view! { <Spacer/> }
    };
    view! {
        <Column gap={9.0}>
            <Text text="Secondary window route: inspector" wrap={true}/>
            <Button key={toggle} action={toggle} label="Show window"/>
            {window}
        </Column>
    }
}
```

**Änderungen überprüfen**

Öffnen Sie das zweite Fenster und überprüfen Sie das Routing von Aktionen nach Fenster-ID.

[Referenz zum Beispiel](/de/libraries/desktop/)

### Zuhörer, JavaBeans und Eigenschaften

Render the current count, increment with Add and return to zero with Reset. The actions mutate the count owned by this screen.

```java
import javax.swing.*;

final class Counter extends JPanel {
    private int count;

    Counter() {
        setLayout(new BoxLayout(this, BoxLayout.Y_AXIS));
        var status = new JLabel("Count 0");
        var increment = new JButton("Add");
        var reset = new JButton("Reset");
        increment.addActionListener(event -> status.setText("Count " + ++count));
        reset.addActionListener(event -> {
            count = 0;
            status.setText("Count 0");
        });
        add(status);
        add(increment);
        add(reset);
    }
}
```

`two_button_counter.rs`

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn counter_with_reset(cx: &mut Scope<'_>) -> Node {
    let count = use_state(|| 0u32);
    let add = on_press(|e| count.update(e, |count| count.saturating_add(1)));
    let reset = on_press(|e| count.set(e, 0));
    view! {
        <View>
            <Text text={format!("Count {}", count.get())}/>
            <Button action={add} label="Add"/>
            <Button action={reset} label="Reset"/>
        </View>
    }
}
```

**Änderungen überprüfen**

Press Add twice, then Reset. The counter shows 2 and then 0.

### Tabellenmodelle und Auswahl

Spaltentypen verschieben und sortieren, um zu markieren Speichern Sie die Auswahl anhand der Datensatz-ID, da sich der Zeichenfolgenindex beim Filtern ändert.

`table.rs`

```rust
use ffcrate::{Node, Track, component, hooks::Scope, view};
use ffcrate_table::{Column, Date, DateRange, Table};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let single_day = use_state(|| false);
    let filter = on_press(|e| single_day.update(e, |value| !value));
    let at = |day| Date::new(2026, 11, day).unwrap();
    let rows = [(1_u64, at(20), 880_u32), (2, at(21), 720), (3, at(22), 946)];
    type Row = (u64, Date, u32);
    let columns = |project: fn(&Row) -> Node, output: fn(&Row) -> Node| {
        [
            Column::new("project", "Project", Track::Pixels(90.0), project),
            Column::new("total", "Completed", Track::Fr(1.0), output),
        ]
    };
    let end = if *single_day.get() {
        "2026-11-20"
    } else {
        "2026-11-22"
    };
    let range = DateRange::parse("2026-11-20", end).unwrap();
    let count = rows.iter().filter(|row| range.contains(row.1)).count();
    let caption = format!("Entries in period: {count}");

    let columns = columns(
        |row| view! { <Text text={format!("№{}", row.0)}/> },
        |row| view! { <Text text={format!("{} items", row.2)}/> },
    );
    view! {
        <Column gap={8.0}>
            <Text text={caption}/>
            <Button key={filter} action={filter} label="One day / three days"/>
            <Table key={25} label="Projects" columns={&columns} rows={&rows} row_id={|row| row.0}
                   period={(range, |row| row.1)} height={140.0}/>
        </Column>
    }
}
```

**Änderungen überprüfen**

Sortieren und filtern Sie die Tabelle und führen Sie dann einen Befehl über den ausgewählten Auftrag aus.

[Referenz zum Beispiel](/de/libraries/table/)

### JVM Code, SQL und Validierung

Speichern Sie den JVM-Dienst für den Vertrag, wo er andere Anwendungen bedient. Übertragen Sie lokale Transaktionsanforderungen an den ersten Rust-Adapter.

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

Überprüfen Sie den Transaktionsfehler, wiederholen Sie ihn und ziehen Sie ihn mit Anführungszeichen als Parameter.

### Langfristige Operationen

Senden Sie Nachrichten an den Task-Key. Aktualisieren Sie den Baum im UI-Stream durch das Fortschrittsereignis.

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

Führen Sie die Operation aus und stellen Sie sicher, dass die Benutzeroberfläche verfügbar bleibt, und stornieren Sie dann.

[Referenz zum Beispiel](/de/libraries/hooks/#api)

23,605 GitHub · OpenJDK Sterne bei 2026-12-04. [Indikatorquelle](https://github.com/openjdk/jdk)

## Vergleich mit FFCrate

### Layout und Veranstaltungen

#### `Java / JVM`

Swing stellt die Panels mit Layout-Managern zusammen, und Aktionen und Updates sind an den AWT Event Manager gebunden.

[Projektdokumentation](https://docs.oracle.com/javase/tutorial/uiswing/concurrency/dispatch.html)

#### FFCrate

Mit FFCrate können Sie Aktionen explizit über Scene::update simulieren und ein Layout aus gemeinsam genutzten Rust-Knoten zusammenstellen.

[FFCrate-Dokumentation](/de/libraries/core/)

### Window und Web Pilot

#### `Java / JVM`

JavaFX-Gruppen wechseln in Szenengraphen und erstellen unabhängige Bühnenfenster.

[Projektdokumentation](https://openjfx.io/openjfx-docs/)

#### FFCrate

FFCrate verwendet ein einzelnes Eingabe-, Fenstermanagement- und UI-Modell. Der Tischbildschirm kann im Web mit dem vorherigen JVM-Server pilotiert und separat nativ geöffnet werden.

[FFCrate-Dokumentation](/de/libraries/desktop/)

## Ursprüngliches Verhalten erfassen

Separate UI-Klassen von DAOs, Hintergrundaufgaben und Geschäftsregeln: Markieren Sie EDT/JavaFX Application Thread, JNI, tabellenspezifische Modelle und DAO-Transaktionen.

## Ansicht portieren

Lassen Sie Spring- oder JVM-Dienste hinter dem alten API . Ersetzen Sie für UI Panels und Listener durch Szene/Node, TableModel mit Strings mit stabilen Identifikatoren und ffcrate-table .

## Daten und Host

Verschieben Sie JDBC, Sortieren und Dateien durch einen expliziten Vertrag. Für Android , überlassen Sie den absichtlichen Verbrauch Aktivität. Für einen Swing-Pilot unter Linux verwenden Sie einen Browser-Host oder speichern Sie den aktuellen nativen Container.

## Beide Versionen vergleichen

Vergleichen Sie String-Export, Lokalisierungssortierung, Nachahmung einer langen DAO und Abschluss einer Anwendung in einer nicht unterstützten Umgebung.

[Projektdokumentation](https://docs.oracle.com/javase/tutorial/uiswing/)

## Bibliotheken und Werkzeuge

- [JUnit](/de/migrate/java/junit/index.md)
- [ORM für Hibernation](/de/migrate/java/hibernate/index.md)
- [JavaFX / OpenJFX](/de/migrate/java/javafx/index.md)
- [Jackson](/de/migrate/java/jackson/index.md)
- [JDBC](/de/migrate/java/jdbc/index.md)
- [Zimmer](/de/migrate/java/room/index.md)
- [Swing/AWT](/de/migrate/java/swing/index.md)
- [WorkManager](/de/migrate/java/workmanager/index.md)
