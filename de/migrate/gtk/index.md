# GTK → FFCrate

Portiere eine GTK-Ansicht und prüfe Aktionen, Tastaturfokus und Listenauswahl.

## API-Zuordnung

| Im Originalentwurf | Im FFCrate |
| --- | --- |
| `GtkBuilder, GtkWidget, GSignal` | `View, Rust Node, Action` |
| `GLib MainContext, Idle, GTask` | Worklet und Team Line |
| `GListModel, GtkListItemFactory, SelectionModel` | VirtualRows, Record Key |
| `AdwApplicationWindow, GtkSettings` | `WindowSpec, ColorRole, host adapter` |

## Funktion portieren

Verschieben Sie einen Bildschirm zu den gleichen Eingabedaten.

### Widgets, Eigenschaften und Signale

Pass a title and an urgent flag. Both rows show the title and add Urgent only when the flag is true.

```rust
use gtk4 as gtk;
use gtk::prelude::*;

fn order_row(title: &str, urgent: bool) -> gtk::Box {
    let row = gtk::Box::new(gtk::Orientation::Horizontal, 8);
    row.append(&gtk::Label::new(Some(title)));
    if urgent { row.append(&gtk::Label::new(Some("Urgent"))); }
    row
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

### MainContext und Asynchronität

Speichern Sie die Lebensdauer des nativen Adapters in seinem Zyklus, und die Bridge überträgt das Ergebnis durch ein dediziertes Ereignis an die Szene.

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

Schließen Sie das Fenster, bevor die Aufgabe abgeschlossen ist, prüfen Sie auf Abbruch.

[Referenz zum Beispiel](/de/libraries/hooks/#api)

### ListView, Fabriken und Auswahl

Schreiben Sie die Linienfabrik und das Auswahlmodell separat neu.

`virtual_rows.rs`

```rust
use ffcrate::{Node, hooks::Scope, view};

fn virtual_rows(_cx: &mut Scope<'_>) -> Node {
    let rows: Vec<_> = (1..=40)
        .map(|i| {
            view! {
                <Row padding={6.0} gap={14.0}>
                    <Text text={format!("Entry {i:02}")}/>
                    <Text text={format!("{} items", 300 + i * 8)}/>
                </Row>
            }
        })
        .collect();
    view! { <VirtualRows key={14} height={161.0} row_height={32.0} overscan={3}>{rows}</VirtualRows> }
}
```

**Änderungen überprüfen**

Beim Sortieren wird derselbe Datensatz hervorgehoben, und die Schriftrolle bleibt im neuen Bereich.

[Referenz zum Beispiel](/de/components/virtual-rows/)

### Libadwaita, Themen und Gastgeber

Verschieben Sie Token und Größen, überprüfen Sie den Systemhost der Zielplattform. Für die erforderlichen Linux-Integrationen planen Sie eine Boundary- und Event-Loop-Validierung.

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

Wechseln Sie auf einem unterstützten Host das Thema und wiederholen Sie den Fenstergrößentest.

[Referenz zum Beispiel](/de/libraries/theme/)

1.719 GitHub · GTK Spiegelsterne bei 2026-12-04. [Indikatorquelle](https://github.com/GNOME/gtk)

## Vergleich mit FFCrate

### Schnittstellenentwicklungen

#### `GTK`

GTK verwendet GObject-Eigenschaften und Signale, Layouts und Systemereigniszyklen.

[Projektdokumentation](https://docs.gtk.org/gtk4/)

#### FFCrate

FFCrate erstellt ein natives Fenster oder DOM aus typisierten Rust-Knoten. Systemaufgaben gehören zum Host, und die Reihenfolge des Bildschirms kann ohne das Betriebssystem in Testkit reproduziert werden.

[FFCrate-Dokumentation](/de/libraries/core/)

### Adaptive Komponenten

#### `GTK`

Libadwaita baut adaptive GTK-Bildschirme mit vorgegebenen visuellen Konventionen.

[Projektdokumentation](https://gnome.pages.gitlab.gnome.org/libadwaita/doc/main/)

#### FFCrate

FFCrate kombiniert Designs, Layout und Popup-Layer zu gemeinsamen Komponenten. Ein Satz von Token funktioniert, wenn Sie einen Bildschirm von einem Desktop auf einen mobilen oder Browser-Host übertragen.

[FFCrate-Dokumentation](/de/libraries/theme/)

## Ursprüngliches Verhalten erfassen

Identifizieren Sie GObject-Eigenschaften, Aktionen, .ui/.gresource, GLib-Hauptkontext und Wayland/X11/Portalabhängigkeiten.

## Ansicht portieren

Verwenden Sie für den Piloten einen FFCrate-unterstützten Host, schreiben Sie Container, Signale und ListModel neu. Der Webpilot kann das GTK-Produkt während des Transfers unter Linux speichern.

## Daten und Host

Speichern Sie die Systemregistrierung und die Linux-Einstellungen aus demselben Prozess, während Sie den Bildschirm verschieben.

## Beide Versionen vergleichen

Vergleichen Sie die Zwei-Wege-Bearbeitung, a11y für Auflistung, Dateiauswahl und Neustart von Arbeit.

[Projektdokumentation](https://docs.gtk.org/gtk4/)

## Bibliotheken und Werkzeuge

- [Playwright](/de/migrate/gtk/playwright/index.md)
- [SQLite](/de/migrate/gtk/sqlite/index.md)
- [GStreamer](/de/migrate/gtk/gstreamer/index.md)
- [gtk-rs](/de/migrate/gtk/gtk-rs/index.md)
- [GLib/GObject](/de/migrate/gtk/glib/index.md)
- [Libadwaita](/de/migrate/gtk/libadwaita/index.md)
- [Wayland / Linux Desktop](/de/migrate/gtk/wayland/index.md)
