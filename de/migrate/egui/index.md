# egui → FFCrate

Übertrage ein Immediate-Mode-Panel in eine Szene mit expliziten Aktionen und stabilen Widget-Schlüsseln.

## API-Zuordnung

| Im Originalentwurf | Im FFCrate |
| --- | --- |
| `Ui::vertical, ui.label, response.clicked` | Node, Scene::view und Szene:::update |
| `Id, Memory, persistent state` | Scope::use_state und stabile Schlüssel |
| `CentralPanel, Grid, ScrollArea` | `View, ScrollView, ffcrate-table` |
| `Painter, Shape, paint callback` | `Vector/Canvas, ffcrate-graphics` |
| `eframe::App, winit Window, EventLoop` | Desktop: Anwendung und WindowSpec |

## Funktion portieren

Verschieben Sie einen Bildschirm zu den gleichen Eingabedaten.

### Personalaufbau und explizite Knoten

Render the current count, increment with Add and return to zero with Reset. The actions mutate the count owned by this screen.

```rust
fn counter(ui: &mut egui::Ui, count: &mut u32) {
    ui.label(format!("Count {count}"));
    if ui.button("Add").clicked() { *count = count.saturating_add(1); }
    if ui.button("Reset").clicked() { *count = 0; }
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

### Status und Kennungen

Wählen Sie den Status des Tools und die konstanten Parameter. Speichern Sie den Zeitwert in Scope. Speichern Sie die Bilder zur Wiederherstellung in Ihrem eigenen Format.

`use_state.rs`

```rust
use ffcrate::{Node, component, view};

#[component]
fn counter() -> Node {
    let count = use_state(|| 0_u32);
    let add = on_press(|event| {
        count.update(event, |value| value.saturating_add(1));
    });
    view! { <Button action={add} label={format!("Count {}", count.get())} /> }
}
```

**Änderungen überprüfen**

Duplizieren Sie das Panel und überprüfen Sie den unabhängigen Status der Instanzen.

[Referenz zum Beispiel](/de/libraries/hooks/#api)

### Panel, ScrollArea und Tabelle

Große Tische werden anhand der sichtbaren Zeilen und der Schriftrolle beurteilt.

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

Ändern Sie die Fensterbreite und sortieren Sie die Tabelle mit einem aktiven Filter.

[Referenz zum Beispiel](/de/libraries/table/)

### Zeichnen und eigener Bereich

Übersetzen Sie das Symbol und die statische Geometrie getrennt von der GPU-Passage. Wenn der Callback wgpu-Texturen zeichnet, entwerfen Sie eine Hostoberfläche mit einem klaren Lebenszyklus.

`icon.rs`

```rust
use crate::ControlIcon;
use ffcrate::{Align, ColorRole, IconSize, Node, hooks::Scope, view};

fn icon(_cx: &mut Scope<'_>) -> Node {
    view! {
        <Row align={Align::Center} gap={8.0}>
            <Icon glyph={ControlIcon::Checkmark} icon_size={IconSize::L} color_role={ColorRole::Positive}/>
            <Text text="Project ready"/>
        </Row>
    }
}
```

**Änderungen überprüfen**

Vergleichen Sie die Skala des DPI und trennen Sie die Kosten für die Zeichnung von der Datenberechnung.

[Referenz zum Beispiel](/de/components/icon/)

### Einbettung, Fenster und Veranstaltungen

Legen Sie Ereignisschleifenbesitzer, DPI-Quelle und Fensterstatus fest: Überprüfen Sie auf einem anderen Fensterhost die Plattformunterstützung, bevor Sie sie ersetzen.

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

Rollen, wiederherstellen und öffnen Sie ein zweites Fenster mit dem richtigen Namen und Fokus.

[Referenz zum Beispiel](/de/libraries/desktop/)

32.637 GitHub-Sterne bei 2026-12-04. [Indikatorquelle](https://github.com/emilk/egui)

## Vergleich mit FFCrate

### Interface-Lebenszyklus

#### `egui`

egui baut die Benutzeroberfläche im sofortigen Modus auf und verknüpft den internen Speicher des Widgets mit seiner ID.

[Projektdokumentation](https://github.com/emilk/egui)

#### FFCrate

FFCrate organisiert Schlüssel, bearbeitbaren Zustand und Lebenszyklus in einem gehaltenen Baum, zum Beispiel behält der Editor Zustand und Fokus bei, wenn er durch Portal übertragen wird.

[FFCrate-Dokumentation](/de/components/portal/)

### Browser-Schnittstelle

#### `egui`

egui verwendet eframe, um eine Anwendung in einer nativen oder Webumgebung auszuführen.

[Projektdokumentation](https://docs.rs/eframe/latest/eframe/)

#### FFCrate

FFCrate kann semantisches HTML produzieren, DOM hydratisieren und Browserformulare verwenden. Ein Story-Verzeichnis verknüpft bestimmte Szenen mit einem nativen Host.

[FFCrate-Dokumentation](/de/libraries/web/)

## Ursprüngliches Verhalten erfassen

Finden Sie alle ID-Quellen, Frame-Eingabeabhängigkeit, manuelle Farbanrufe, egui:::Memory und Strg/Command Listening.

## Ansicht portieren

Umschreiben von CentralPanel und SidePanel als stabile View/CollapsibleSidebar, Galerien als FlashList. Zum Zeichnen, Zerlegen von Form, Zuschneiden, Koordinaten und Treffertest durch Canvas-Layer.

## Daten und Host

Speichern Sie die serialisierten Daten und legen Sie das Redraw-Load in eine unabhängige Ereignissenke.

## Beide Versionen vergleichen

Vergleichen Sie Tastatur, DPI und Fenster beim Weiterleiten, schwenken Sie eine große Grafik und stellen Sie nach dem Aktualisieren gespeicherte Daten wieder her.

[Projektdokumentation](https://github.com/emilk/egui)

## Bibliotheken und Werkzeuge

- [wgpu](/de/migrate/egui/wgpu/index.md)
- [Winzling](/de/migrate/egui/winit/index.md)
- [embedded-graphics](/de/migrate/egui/embedded-graphics/index.md)
- [Riefen](/de/migrate/egui/rive/index.md)
- [egui_plot](/de/migrate/egui/egui-plot/index.md)
- [eFrame](/de/migrate/egui/eframe/index.md)
- [egui_extras](/de/migrate/egui/egui-extras/index.md)
- [Embedded Slint / Embedded-Grafik](/de/migrate/egui/embedded/index.md)
