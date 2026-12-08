# PrimeVue → FFCrate

Bibliothek · Teilabdeckung

14.448 GitHub-Sterne bei 2026-12-04. [Indikatorquelle](https://github.com/primefaces/primevue)

## API-Zuordnung

| Im Originalentwurf | Im FFCrate |
| --- | --- |
| `InputText, Select, usePrimeVue` | `Field, Select, ColorRole` |
| `DataTable, Dialog, Menu` | `ffcrate-table, Dialog, ContextMenu` |

## Funktion portieren

Theme-Token, Feldzustände und Overlays übertragen. DataTable ist in eine Reihe von Spalten, Filterhandlern und einem Auswahlmodell mit stabilen IDs unterteilt.

### Felder, Auswahl- und Themenoptionen

Übertragen Sie Wert, Beschriftungsoptionen und leeren Wert. Die Elementvorlage ist Ihre eigene Funktion, der deaktivierte Zustand und der Fokuszustand sind Ihre Eigenschaften.

`select.rs`

```rust
use ffcrate::{ActionKind, Node, Select, SelectOption, SelectState, hooks::Scope, view};

fn select(cx: &mut Scope<'_>) -> Node {
    let key = cx.action("lines");
    let options = [
        SelectOption::new(1, "Design"),
        SelectOption::new(2, "Research"),
        SelectOption::new(3, "Writing"),
    ];
    let picker = Select::new(key, cx.action("choose"), "Category", &options).searchable(true);
    // The picker routes every event kind to the same action ID.
    for kind in [
        ActionKind::Press,
        ActionKind::Change,
        ActionKind::ItemPress,
        ActionKind::Key,
    ] {
        cx.on("choose", kind, |e| {
            let mut state = SelectState::load(e.model, e.action.window, key);
            if picker.update(&mut state, e.action, e.commands) {
                state.store(e.model, e.action.window, key);
            }
        });
    }
    let state = SelectState::load(cx.model(), cx.window(), key);
    view! { <Select control={picker} state={&state}/> }
}
```

**Änderungen überprüfen**

Wählen Sie die Option von der Tastatur aus und überprüfen Sie die Sichtbarkeit von langem Text.

[Referenz zum Beispiel](/de/components/select/)

### Tisch und Overlays

Verschieben Sie das Sortiermodell, den Filter und die String-Aktionen und definieren Sie die Layer-Regeln getrennt von den Daten.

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

Sortieren Sie die Tabelle und öffnen Sie das Menü des ausgewählten Eintrags.

[Referenz zum Beispiel](/de/libraries/table/)

## Ergebnis prüfen

Überprüfen Sie die Popup-Tastatur, den Mehrwertfilter, die Zeilenauswahl nach dem Sortieren und das mobile Layout.

## Was FFCrate unterstützt

Überprüfen Sie bei komplexer DataTable den Zeichenfolgebaum separat, laden Sie Seiten vom Server und verknüpfen Sie Formularfelder.

[FFCrate-Dokumentation](/de/libraries/controls/) · [Primärquelle](https://primevue.dev/)
