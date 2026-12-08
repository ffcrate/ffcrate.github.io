# Swing / AWT → FFCrate

UI-Tulkit · Teilbeschichtung

## API-Zuordnung

| Im Originalentwurf | Im FFCrate |
| --- | --- |
| `JFrame, JPanel, JButton, ActionListener` | `WindowSpec, Node, Button, Action` |
| `JTable, TableModel, TableRowSorter` | ffcrate-table, Zeilen-ID und gemeinsamer Filter |

## Funktion portieren

Ersetzen Sie JFrame/JPanel und Layout-Manager durch Anwendung und Ansicht. Speichern Sie ActionListener, TableModel und DocumentListener und lassen Sie I/O aus der UI-Schleife.

### JFrame, Panels und Events

Ein Clean Model Handler arbeitet getrennt vom Erstellen von Nodes.

`reducer.rs`

```rust
use ffcrate::{Action, ActionKind, Model, Node, Scene, View, WindowCommand, view};

const ADD: u64 = 10;
const RESET: u64 = 11;
struct Counter;

impl Scene for Counter {
    fn view(&self, model: &Model, _: &View) -> Node {
        let count = model.get("count").parse::<u32>().unwrap_or_default();
        view! {
            <View class="p-6 gap-4 bg-canvas">
                <Text class="text-2xl text-primary" text={format!("Count {count}")} />
                <Button action={ADD} label="Add" />
                <Button action={RESET} label="Reset" />
            </View>
        }
    }

    fn update(&self, model: &mut Model, action: &Action, _: &mut Vec<WindowCommand>) {
        let current = model.get("count").parse::<u32>().unwrap_or_default();
        let next = match (action.kind, action.id) {
            (ActionKind::Press, ADD) => current.saturating_add(1),
            (ActionKind::Press, RESET) => 0,
            _ => return,
        };
        model.set("count", next.to_string());
    }
}
```

**Änderungen überprüfen**

Überprüfen Sie den kurzen Tipp, Enter und geänderten Text nach dem Ereignis.

### Tisch, Renderer, Sortierer

Sortieren und Auswählen übertragen, dann Zellen-Editoren, die resultierende Tabellenposition in die Datenbereichsdatensatz-ID übersetzen.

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

Sortieren Sie die Tabelle und führen Sie eine Operation in der ausgewählten Zeile aus.

[Referenz zum Beispiel](/de/libraries/table/)

## Ergebnis prüfen

Vergleichen Sie Tabellenbearbeitung, Fokus, Menüverknüpfung, Dateidialog und modales Fensterschließen.

## Was FFCrate unterstützt

Swing L & F, AWT Peer und vorgefertigter Linux-Host sind nicht portabel.

[FFCrate-Dokumentation](/de/libraries/desktop/) · [Primärquelle](https://docs.oracle.com/javase/tutorial/uiswing/)
