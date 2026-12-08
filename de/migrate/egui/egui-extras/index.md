# egui_extras → FFCrate

Bibliothek · Teilabdeckung

## API-Zuordnung

| Im Originalentwurf | Im FFCrate |
| --- | --- |
| `TableBuilder, Column::auto, striped` | ffcrate-table, RowId, Spaltendiagramm |
| `install_image_loaders, RetainedImage` | ffcrate-assets, Bild und Grenzen |

## Funktion portieren

Verschieben Sie TableBuilder und Spalten in ffcrate-table . Legen Sie Spaltengrößen, stabile Zeilenschlüssel, Sortier- und Datenauswahlrichtlinien fest.

### Spalten und Leinenstäbe

Vergleichen Sie die Breiten und die Reihenfolge der Lautsprecher. Speichern Sie die Auswahl nach ID und prüfen Sie den Schutz vor visueller Permutation.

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

Ändern Sie die Breite des Fensters und sortieren Sie die Tabelle.

[Referenz zum Beispiel](/de/libraries/table/)

### Downloader und Resource Rendering

Laden Sie die Asset-Entfernung aus dem Frame herunter, übertragen Sie die fertige Ressource oder das Fallback.

`image.rs`

```rust
use ffcrate::{ImageFit, Node, component, hooks::Scope, view};

#[component]
fn image(cx: &mut Scope<'_>) -> Node {
    let cover = use_state(|| false);
    let fit = on_press(|e| cover.update(e, |value| !value));
    let (mode, label) = if *cover.get() {
        (ImageFit::Cover, "to register")
    } else {
        (ImageFit::Contain, "fill in")
    };
    view! {
        <Column gap={8.0}>
            <Image src="/assets/preview/press.png" accessible_name="Illustration of the print" height={122.0} fit={mode}/>
            <Button key={fit} action={fit} label={label}/>
        </Column>
    }
}
```

**Änderungen überprüfen**

Öffnen Sie den Bildschirm mit einem lokalen Bild und einer fehlenden Fernbedienung.

[Referenz zum Beispiel](/de/components/image/)

## Ergebnis prüfen

Überprüfen Sie die Schriftrolle des langen Tisches, speichern Sie Auswahl, Tastatur und den Zustand des leeren Tisches.

## Was FFCrate unterstützt

Lokale SVG-, TIFF- und beliebige Image-Loader überprüfen die Fähigkeiten des Hosts.

[FFCrate-Dokumentation](/de/libraries/table/) · [Primärquelle](https://docs.rs/egui_extras/latest/egui_extras/)
