# Table

Zeige Datensätze in typisierten Spalten mit Sortierung, Auswahl und Datumsfilter.

Plattformen - macOS, Windows und das Web.

[Storybook-Steuerungen](/playground/components/table/) · [Eingebautes Beispiel](/playground/embed/components/table/)

Verwendete Bibliotheken sind ffcrate-table.

## JSX

```rust
use ffcrate::{Node, component, hooks::Scope, view};
use ffcrate_table::{Column, Table};

#[component]
fn example(cx: &mut Scope<'_>, columns: &[Column<(u64, String)>], rows: &[(u64, String)]) -> Node {
    let key = cx.action("results");
    view! { <Table key={key} label="Activity" columns={columns} rows={rows} row_id={|row| row.0}/> }
}
```

## Beispiel

```rust
use ffcrate::{Node, Track, component, hooks::Scope, view};
use ffcrate_table::{Column, Sort, Table};

#[component]
fn table(cx: &mut Scope<'_>) -> Node {
    let sorting = knob(cx, "table", "sort").to_owned();
    let count = knob(cx, "table", "rows").parse::<u64>().unwrap_or(6);
    let ascending = use_state(|| true);
    let observed = use_state(String::new);
    let direction = if *observed.get() == sorting {
        *ascending.get()
    } else {
        sorting != "desc"
    };
    let reorder = on_press(|e| {
        observed.set(e, sorting.clone());
        ascending.set(e, !direction);
    });
    let data: Vec<_> = (1..=count)
        .map(|id| (id, (720 + id * 233 % 524) as i32))
        .collect();
    let columns = [
        Column::new(
            "project",
            "Project",
            Track::Pixels(76.0),
            |row: &(u64, i32)| {
                view! { <Text text={format!("№{}", row.0)}/> }
            },
        ),
        Column::new("run", "Completed", Track::Fr(1.0), |row: &(u64, i32)| {
            view! { <Text text={row.1.to_string()}/> }
        })
        .sortable(reorder, |a, b| a.1.cmp(&b.1)),
    ];
    let sort = Sort {
        column: "run",
        ascending: direction,
    };
    view! {
        <Table key={15} label="Projects" columns={&columns} rows={&data}
               row_id={|row| row.0} height={130.0} sort={Some(sort)}/>
    }
}
```

## Methoden

- `new` ( `key, name, &[Column<T>], &[T], fn(&T) → u64` ) - Verwendet Daten und Identifikatoren, die zur Szene gehören.
- `sort` ( `Option<Sort>` ) — Aktive Spalte und Sortierrichtung.
- `period` ( `(DateRange, fn(&T) → Date)` ) - Hinterlässt Zeilen, die in den Zeitraum fallen.
- `selection` ( `(u64, &BTreeSet<u64>)` ) - Kommuniziert die ID der ausgewählten Zeile über ItemPress.
- `height` ( `f32` ) — Höhe des scrollbaren Teils der Tabelle.

### Kolonne und Sortierung

`Column::new` verbindet den Titel, die Breite-Strack und die Funktion, die eine Zelle von `&T` baut. Erteilen Sie den Vergleich über `sortable` und speichern Sie die neue Wert `Sort` in `Scene::update`.

### Periode und Auswahl der Zeilen

Filter wird mit einem Date-Inclusive-Range angegeben. Aktualisieren `DateRange` nach der Feldprüfung, übertragen `period` die Date-Einnahme-Funktion aus der Zeile und ziehen `matching_rows` neben dem Filter. Speichern Sie die ausgewählten IDs getrennt von der angezeigten Reihenfolge.

### Überprüfen Sie im Beispiel

Legen Sie den Datumsbereich fest, sortieren Sie eine Spalte und wählen Sie eine Zeile. Ändern Sie die Sortierreihenfolge und überprüfen Sie, ob derselbe Datensatz ausgewählt bleibt.

[Rust API](/api/rust/ffcrate_table/struct.Table.html)
