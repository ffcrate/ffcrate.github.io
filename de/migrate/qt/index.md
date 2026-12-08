# Qt / QML → FFCrate

Halte Modell, Sortierung und Auswahl einer Qt-Ansicht fest, bevor du sie in JSX nachbaust.

## API-Zuordnung

| Im Originalentwurf | Im FFCrate |
| --- | --- |
| `Item, property, signal, Connections` | Node, State und Action |
| `anchors, RowLayout, ColumnLayout` | View, Flex, Grid und Limitierungen |
| `QAbstractItemModel, dataChanged, QML delegate` | ffcrate-table , ID-Strings, sichtbare Datensätze |
| `QThread, queued signal, Job` | Worklet-, Host- und Typmeldungen |
| `Qt Multimedia, QWindow, platform plugin` | Systempakete, WindowSpec, Host-Kapazitäten |

## Funktion portieren

Verschieben Sie einen Bildschirm zu den gleichen Eingabedaten.

### QML-Baum, Eigenschaften und Signale

Pass a title and an urgent flag. Both rows show the title and add Urgent only when the flag is true.

```qml
import QtQuick
import QtQuick.Layouts

RowLayout {
    required property string title
    required property bool urgent
    Text { text: parent.title }
    Text { visible: parent.urgent; text: "Urgent" }
}
```

`composition.rs`

```rust
use ffcrate::{Node, view};

fn order_row(title: &str, urgent: bool) -> Node {
    view! {
        <Row class="items-center gap-2">
            <Text text={title}/>
            {if urgent { <Text text="Urgent"/> }}
        </Row>
    }
}
```

**Änderungen überprüfen**

Toggle the flag and keep the enclosing row identity unchanged.

### Anker, Layouts und Präsentationen

Separate Positionsanker von Querstreckankern, Größen und Einbuchtungen, bauen komplexe Anker zu Gruppen zusammen.

`layout.rs`

```rust
use ffcrate::{ColorRole, Node, Track, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let wide = use_state(|| true);
    let toggle = on_press(|e| wide.update(e, |value| !value));
    let columns = if *wide.get() {
        vec![Track::Pixels(108.0), Track::Fr(1.0)]
    } else {
        vec![Track::Fr(1.0)]
    };

    view! {
        <Column gap={12.0}>
            <Grid columns={columns} gap={8.0}>

                <Text text="Project Atlas" padding={9.0} radius={6.0} background_role={ColorRole::Control}/>
                <Text text="Design" padding={9.0} radius={6.0} background_role={ColorRole::Control}/>
                <Text text="Project Nova" padding={9.0} radius={6.0} background_role={ColorRole::Control}/>
                <Text text="Research" padding={9.0} radius={6.0} background_role={ColorRole::Control}/>
            </Grid>
            <Button key={toggle} action={toggle} label="Change column count"/>
        </Column>
    }
}
```

**Änderungen überprüfen**

Größe des Fensters ändern und Skalierung aktivieren.

[Referenz zum Beispiel](/de/libraries/layout/)

### Mustertabellen und Delegierte

Verdünnen Sie die String-Daten, die Zellenansicht und die Änderungsbenachrichtigung, senden Sie die Sortierung und den Filter an den Testteil.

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

Aktualisieren Sie einen Anbieter, ohne den aktiven String und Filter zu verlieren.

[Referenz zum Beispiel](/de/libraries/table/)

### Streams und Warteschlangenverbindung

Der Rechencode nimmt die Daten, die ihm gehören. Beachten Sie, welche Objekte im GUI-Stream verbleiben und wann der Produzent endet.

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

Bestätigen Sie die Möglichkeit, das Fenster während der Verarbeitung abzubrechen und zu schließen.

[Referenz zum Beispiel](/de/libraries/hooks/#api)

### Systemmodule, Windows und Ziel-Betriebssystem

Erstellen Sie eine Matrix von Ziel-Betriebssystemen und -Operationen.

`system_capability.rs`

```rust
use ffcrate::system::{Operation, Reply, Request, Status};

fn capabilities(action_id: u64) -> Request {
    Request::capabilities(action_id)
}

fn result(encoded: &str, operation: Operation) -> Result<bool, String> {
    let reply = Reply::decode(encoded).ok_or("Invalid host reply")?;
    if reply.status != Status::Ready {
        return Err(reply
            .message()
            .unwrap_or("Operation unavailable")
            .to_owned());
    }
    Ok(reply.supports(operation))
}
```

**Änderungen überprüfen**

Führen Sie eine Szene auf jedem Host aus, einschließlich nicht verfügbarer Funktionen.

3.134 Sterne GitHub · Qt Base bei 2026-12-04. [Indikatorquelle](https://github.com/qt/qtbase)

## Vergleich mit FFCrate

### Layout und Modell

#### `Qt / QML`

Qt Quick verbindet QML-Bindungen und C++/QObject-Modelle. Qt Widgets verwendet seine Steuerungen und Modelle.

[Projektdokumentation](https://doc.qt.io/qt-6/qtquick-index.html)

#### FFCrate

In FFCrate verknüpfen Rust-Knoten und Aktion die Ansicht direkt mit dem typisierten Modell, und Szene kann auf dem nativen Host und im semantischen DOM veröffentlicht werden.

[FFCrate-Dokumentation](/de/libraries/core/)

### Tabelle und Bericht

#### `Qt / QML`

Qt Model/View verbindet Modell, Repräsentation und Zellendelegierte.

[Projektdokumentation](https://doc.qt.io/qt-6/model-view-programming.html)

#### FFCrate

Die FFCrate-Tabelle akzeptiert getippte Spalten und stabile String-Tasten, und Zeitraum, Filter und Auswahl können durch einzelne Szenarien in einer gemeinsamen Szene verifiziert werden.

[FFCrate-Dokumentation](/de/libraries/table/)

## Ursprüngliches Verhalten erfassen

Inventar QObject Lebensdauer, QAbstractItemModel, QML-Bindungen, Qt Quick Scene Graph und C++ Module. Geben Sie an, wo Linux/embedded erforderlich ist.

## Ansicht portieren

Ersetzen Sie QML-Elemente und QWidget durch View/Node. Signale/Slots passen zu Action und Snapshots, Visual States zu Styles und Transition. Belassen Sie einen vorhandenen Host mit einer dedizierten Oberfläche während der Übergangsphase.

## Daten und Host

Speichern Sie SQLite-Konfiguration und -Schema. Verwenden Sie für C++-Bibliotheken Ihre eigene enge ABI C-Grenze in der empfangenden Anwendung und den eingegebenen Nachrichten.

## Beide Versionen vergleichen

Vergleichen Sie Sortierung und Delegaten, Hotkeys, System-IME, Bildschirmleser und laufende Plattform, bevor Sie den vorherigen Host löschen.

[Projektdokumentation](https://doc.qt.io/qt-6/qtqml-index.html)

## Bibliotheken und Werkzeuge

- [GStreamer](/de/migrate/qt/gstreamer/index.md)
- [Qt Quick / QML](/de/migrate/qt/qt-quick/index.md)
- [Qt Multimedia](/de/migrate/qt/qt-multimedia/index.md)
- [Embedded Slint / Embedded-Grafik](/de/migrate/qt/embedded/index.md)
- [Qt-Graphen](/de/migrate/qt/qt-graphs/index.md)
- [Qt Modell/Ansicht](/de/migrate/qt/qt-model-view/index.md)
- [Qt SQL](/de/migrate/qt/qt-sql/index.md)
- [Wayland / Linux Desktop](/de/migrate/qt/wayland/index.md)
