# Material UI → FFCrate

Bibliothek · Teilabdeckung

99.438 GitHub-Sterne bei 2026-12-04. [Indikatorquelle](https://github.com/mui/material-ui)

## API-Zuordnung

| Im Originalentwurf | Im FFCrate |
| --- | --- |
| `Button, TextField, CircularProgress` | `Button, Field, Progress` |
| `createTheme, sx, palette` | Thema, ColorRole, Klassen |
| `MUI Dialog, Popover, Menu` | `Dialog, Popover, ContextMenu` |
| `MUI X DataGrid, getRowId, sortModel` | ffcrate-table, Zeilen-ID, Filter |

## Funktion portieren

Übertragen Sie Theme-Token in semantische ColorRole und Klassen. Passen Sie Button/TextField/Select/Dialog an und markieren Sie DataGrid, DatePicker oder ComboBox in separate Verträge.

### Button, TextField und Indikatoren

Vergleichen Sie Größe, Variante, Beschriftung, deaktivierte Regeln und Fehlerregeln, um einzugeben, Entwurf/Wert zu speichern und zu überprüfen, wenn Sie senden.

`validation.rs`

```rust
use ffcrate::{ActionKind::*, Node, Semantic, component, hooks::Scope, view};

#[component]
fn amount(cx: &mut Scope<'_>) -> Node {
    let draft = use_state(String::new);
    let saved = use_state(|| 0u32);
    let value = draft.get().trim().parse::<u32>().ok().filter(|n| *n > 0);
    let edit = on(Change, |e| draft.set(e, e.action.value.clone()));
    let submit = on([Press, Submit], |e| {
        if let Some(value) = value {
            saved.set(e, value);
        }
    });
    let error = if value.is_some() {
        ""
    } else {
        "Enter a positive integer"
    };
    view! {
        <Form action={submit}>
            <Field action={edit} label="Quantity" value={draft.get()} error={error}/>
            <Button action={submit} label="Save" enabled={value.is_some()} semantic={Semantic::Submit}/>
            <Text text={format!("Saved {}", saved.get())}/>
        </Form>
    }
}
```

**Änderungen überprüfen**

Überprüfen Sie ReadOnly, Required, Error und Affordable Focus.

### ThemeProvider und Optionen

Verschieben Sie Tokens und übergeordnete Prioritäten. sx mit CSS-Selektoren drücken Komponentenoptionen aus.

`theme.rs`

```rust
use ffcrate::{ColorRole, Node, Theme, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let dark = use_state(|| false);
    let toggle = on_press(|e| dark.update(e, |value| !value));
    let theme = if *dark.get() {
        Theme::Dark
    } else {
        Theme::Light
    };

    view! {
        <Column theme={theme} padding={15.0} gap={9.0} radius={10.0}
                background_role={ColorRole::Surface}>
            <Text text="Project ready" color_role={ColorRole::Positive}/>
            <Button key={toggle} action={toggle} label="Switch panel theme"/>
        </Column>
    }
}
```

**Änderungen überprüfen**

Wechseln Sie beide Themen, überprüfen Sie auf deaktiviert und hohen Kontrast.

[Referenz zum Beispiel](/de/libraries/theme/)

### Dialog, Menü, Popover und Fokus

Explizit den kausalen Übergang des Schließens und Zurückgebens des Fokus angeben, die Reihenfolge der Ebenen im verschachtelten Menü bestätigen.

`dialog.rs`

```rust
use ffcrate::{GlobalId, Node, component, hooks::Scope, view};

#[component]
fn dialog(cx: &mut Scope<'_>) -> Node {
    let open = use_state(|| false);
    let show = on_press(|e| open.set(e, true));
    let close = on_press(|e| open.set(e, false));
    let layer = (*open.get()).then(|| {
        view! {
            <Dialog id={GlobalId::new(30)} title="Check the report?" on_dismiss={close}>
                <Button key={close} action={close} label="Done"/>
            </Dialog>
        }
    });
    view! {
        <View class="items-center">
            <Button key={show} action={show} label="Check the report" />
            {layer}
        </View>
    }
}
```

**Änderungen überprüfen**

Öffnen Sie den Dialog mit der Tastatur, schließen Sie den Escape und geben Sie den Fokus zurück.

[Referenz zum Beispiel](/de/components/dialog/)

### Data Grid and Line Selection

Verschieben Sie das Lautsprecherdiagramm, das Sortiermodell und den Filter in den Zustand. Überprüfen Sie die Bearbeitungszellen und die Virtualisierung auf realer Lautstärke.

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

Wenden Sie den Zeitraum an und sortieren Sie dann die ausgewählte Zeile.

[Referenz zum Beispiel](/de/libraries/table/)

## Ergebnis prüfen

Überprüfen Sie die deaktivierten, Fokus-, Anforderungs- / Fehlerzustände, Dichte und lokalisierte Formatierung in beiden Themen.

## Was FFCrate unterstützt

Komponenten sind zweckgemäß verfügbar, Varianten, MUI X-Paket, Virtualisierung und verschachtelte Interaktionen werden separat geprüft.

[FFCrate-Dokumentation](/de/libraries/controls/) · [Primärquelle](https://mui.com/material-ui/getting-started/)
