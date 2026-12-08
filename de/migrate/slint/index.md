# Slint → FFCrate

Übertrage Eigenschaften, Callbacks und Listenmodell einer Slint-Komponente in die Rust-Szene.

## API-Zuordnung

| Im Originalentwurf | Im FFCrate |
| --- | --- |
| `export component, in property, callback` | view!, Rust -Argumente, Action |
| `VerticalLayout, HorizontalLayout, GridLayout` | `View::column, View::row, grid` |
| `property binding, for, ModelRc` | `use_memo, Node::children, VirtualRows` |
| `Window, invoke callback, event loop` | `WindowSpec, Scene::update` |
| `slint-interpreter, no_std board, platform` | Canvas-Host, Hardware-Adapter |

## Funktion portieren

Verschieben Sie einen Bildschirm zu den gleichen Eingabedaten.

### Komponenten, Eigenschaften und Callbacks

Pass a title and an urgent flag. Both rows show the title and add Urgent only when the flag is true.

```slint
export component OrderRow inherits Rectangle {
    in property <string> title;
    in property <bool> urgent;

    HorizontalLayout {
        Text { text: root.title; }
        if root.urgent : Text { text: "Urgent"; }
    }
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

### Vertikale und horizontale Container

Verschieben Sie den Abstand, die Polsterung, die Mindestgröße und die Dehnung und messen Sie dann das Raster mit den ursprünglichen Auflösungen.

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

Überprüfen Sie die Breite der Zellen bei einer kleinen Breite und erhöhen Sie die Schriftgröße.

[Referenz zum Beispiel](/de/libraries/layout/)

### Binding, Model und Repeater

Entferne versteckte Berechnungen aus der Eigenschaftsbindung, berechne aus expliziten Eingaben, für ein Array einen stabilen Schlüssel aus dem Wert.

`use_memo.rs`

```rust
use ffcrate::{ActionKind, Node, component, hooks::Scope, view};

#[component]
fn search(cx: &mut Scope<'_>) -> Node {
    let query = use_state(String::new);
    let change = on(ActionKind::Change, |event| {
        query.set(event, event.action.value.clone());
    });
    let input = query.get().clone();
    let matches = use_memo(input.clone(), || {
        let needle = input.trim().to_lowercase();
        ["Atlas", "Notebook", "Wayfinder"]
            .into_iter()
            .filter(|item| item.to_lowercase().contains(&needle))
            .collect::<Vec<_>>()
    });
    view! {
        <View class="gap-2">
            <Field action={change} label="Search projects" value={input} />
            <Text text={matches.join(", ")} />
        </View>
    }
}
```

**Änderungen überprüfen**

Ändern Sie ein Element des vorhandenen Modells, überprüfen Sie den Filter und die Position.

[Referenz zum Beispiel](/de/libraries/hooks/#api)

### Fenster und Veranstaltungslieferung

Ereignisse einem bestimmten Fenster zuweisen und die Reihenfolge der Updates beibehalten Wenn Sie in einen vorhandenen Zyklus eingebettet sind, identifizieren Sie den Besitzer der Befehle.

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

Drücken Sie die Taste aus zwei Fenstern und prüfen Sie, wo sich der Zustand ändert.

### Eingebauter Host und Prototyping

Bei einem nicht standardmäßigen Controller sperren Sie das Protokoll und lassen Sie das Hardware-Rendering auf der alten Seite, bis der Adapter überprüft ist.

`host_command.rs`

```rust
enum Command {
    OpenOrder(u64),
    Cancel,
}

fn decode(name: &str, payload: &str) -> Option<Command> {
    match name {
        "open-order" => Some(Command::OpenOrder(payload.parse().ok()?)),
        "cancel" if payload.is_empty() => Some(Command::Cancel),
        _ => None,
    }
}
```

**Änderungen überprüfen**

Messen Sie die Speicher- und Bildrate auf der Platine und prüfen Sie den Verlust einer Berührung.

24.812 GitHub-Sterne bei 2026-12-04. [Indikatorquelle](https://github.com/slint-ui/slint)

## Vergleich mit FFCrate

### Beschreibung des Bildschirms

#### `Slint`

Slint beschreibt Eigenschaften, Rückrufe und einen visuellen Baum in .slint und koppelt sie mit Rust- oder C++-Code.

[Projektdokumentation](https://docs.slint.dev/latest/docs/slint/)

#### FFCrate

FFCrate beschreibt den Baum durch Rust und view! mit Rust-Typ-Verifizierung. Benutzer-Widget kann in der gleichen Datei wie der Handler seines Status geschrieben werden.

[FFCrate-Dokumentation](/de/libraries/macros/)

### Native und browserbasierte Ausgabe

#### `Slint`

Mit Slint können Sie verschiedene Ausgabeschnittstellen auswählen, auch die unter Embedded.

[Projektdokumentation](https://docs.slint.dev/latest/docs/slint/guide/platforms/embedded/)

#### FFCrate

Native FFCrate-Hosts lesen einen gemeinsamen Canvas-Baum, und der Webhost projiziert Semantik in das DOM und exportiert Seiten aus demselben Code.

[FFCrate-Dokumentation](/de/libraries/web/)

## Ursprüngliches Verhalten erfassen

Demontage der Komponente aus öffentlichen Properties, Callbacks, StandardListView und State/Transition. Entfernen Sie die minimale Fenstergröße und Plattform-Builds.

## Ansicht portieren

Sammeln Sie View/Node und Widgets, übertragen Sie die Eigenschaft Bindung an einen berechenbaren Wert, Callback zu Aktion. Deklarieren Sie Transition oder Motion separat und speichern Sie die Schlüssel zu dynamischen Listen.

## Daten und Host

Verbinden Sie die freigegebene Rust-Domäne direkt, ersetzen Sie das Fenster und die Ereignisschleife. Bereiten Sie für den Mikrocontroller das Canvas und den Eingabeadapter für ein bestimmtes Board vor.

## Beide Versionen vergleichen

Vergleichen Sie 1x/2x Skala, Fokusreihenfolge und Layout-Phasenzähler. Für MCUs benötigen Sie RAM-Messung, Binärgröße und Aktualisierungszyklus auf der Platine.

[Projektdokumentation](https://docs.slint.dev/latest/docs/slint/)

## Bibliotheken und Werkzeuge

- [embedded-graphics](/de/migrate/slint/embedded-graphics/index.md)
- [Embedded Slint / Embedded-Grafik](/de/migrate/slint/embedded/index.md)
- [Slint Dolmetscher](/de/migrate/slint/slint-interpreter/index.md)
- [Slint Model / ModelRc](/de/migrate/slint/slint-model/index.md)
- [Wayland / Linux Desktop](/de/migrate/slint/wayland/index.md)
