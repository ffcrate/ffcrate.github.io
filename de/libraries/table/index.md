# Tabellen

Definiere Spalten mit Rust-Typen, sortiere Einträge, wähle Zeilen aus und filtere nach einem Datumsbereich mit beiden Grenztagen.

Plattformen — macOS · Windows · Web.

Setze Breite und Zellansicht in `Column<T>`. Mit einer Vergleichsfunktion wird die Spalte sortierbar. `DateRange` schließt Anfangs- und Enddatum ein.

Speichere Sortierung und ausgewählte IDs im Modell. Die Tabelle hält die Kopfzeile sichtbar und bindet einen Zeilenbereich ein.

## Schnellstart

macOS oder Windows · aus der Wurzel des Reservators

```sh
cargo run --locked --offline -p ffcrate-gallery
```

Legen Sie einen Datumsbereich fest und sortieren Sie eine Spalte in der Aktivitätstabelle.

## JSX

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

## Verwendung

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
            <Button key={filter} action={filter} label={caption}/>
            <Table key={25} label="Projects" columns={&columns} rows={&rows} row_id={|row| row.0}
                   period={(range, |row| row.1)} height={140.0}/>
        </Column>
    }
}
```

## Rust API

### Tisch und Tabelle

- [`Column`](/api/rust/ffcrate_table/struct.Column.html) Beschreibt die Zelle, die Breite und gegebenenfalls den Komparator.
- [`Table::period`](/api/rust/ffcrate_table/struct.Table.html#method.period) Schließt Zeilen außerhalb des Kalenders aus.
- [`Table::selection`](/api/rust/ffcrate_table/struct.Table.html#method.selection) - Verbindet die Auswahl auf dem gespeicherten Satz von ID.
- [`Sort::toggle`](/api/rust/ffcrate_table/struct.Sort.html#method.toggle) Wechselt die Richtung der ausgewählten Spalte.

### Kalenderwerte

- [`Date`](/api/rust/ffcrate_table/struct.Date.html) Kalenderdatum mit Zulässigkeitsprüfung.
- [`DateRange::parse`](/api/rust/ffcrate_table/struct.DateRange.html#method.parse) - Lies zwei Grenzen im Format von GYGG-MM-DD.
- [`RangeError`](/api/rust/ffcrate_table/enum.RangeError.html) - Fehler beim Parsen und der Reihenfolge der Grenzen.

## Beschränkungen

- Die Sortierung und die ausgewählten IDs werden von der App gespeichert. Bei der Filterung wählen Sie aus, ob Sie die Auswahl der versteckten Zeilen speichern müssen.
