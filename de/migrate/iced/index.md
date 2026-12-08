# iced → FFCrate

Übernimm Nachrichten und Update-Logik. Ersetze den Widget-Baum und ordne Tasks und Abonnements dem Host zu.

## API-Zuordnung

| Im Originalentwurf | Im FFCrate |
| --- | --- |
| `application, view, update, Message` | `Scene::view, Scene::update, Action` |
| `Task::perform, Subscription` | Worklet, Reinigungseffekt, StoreSignal |
| `Row, Column, Length::Fill, Theme` | Ansicht, Flex, Basis, Rollen der Farben |
| `text_input::Id, scrollable::Id` | ElementRef und Node Commands |

## Funktion portieren

Verschieben Sie einen Bildschirm zu den gleichen Eingabedaten.

### Elm Ansicht / Update und Nachricht

Both reducers receive a typed message and modify the supplied counter.

```rust
enum Message { Add, Reset }

fn update(count: &mut u32, message: Message) {
    match message {
        Message::Add => *count = count.saturating_add(1),
        Message::Reset => *count = 0,
    }
}
```

`counter_reducer.rs`

```rust
enum Message {
    Add,
    Reset,
}

fn update(count: &mut u32, message: Message) {
    *count = match message {
        Message::Add => count.saturating_add(1),
        Message::Reset => 0,
    };
}
```

**Änderungen überprüfen**

Dispatch Add twice and Reset. Both reducers produce 1, 2 and 0.

### Aufgabe und Abonnement

Eine Single-Result-Aufgabe und ein Langzeit-Abonnement tragen unterschiedliche Verträge mit sich. Events kommen durch ID- und Relevanz-Tests zum Modell.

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

Abbrechen der Berechnung, Fortschritt vergleichen und neu starten.

[Referenz zum Beispiel](/de/libraries/hooks/#api)

### Widgets, Längen und Ansichten

Berechnen Sie eine Regel für die Raumzuweisung in jeder Achse, übertragen Sie das Thema auf semantische Rollen und testbare Varianten.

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

Vergleichen Sie kurzen und langen Text mit der gleichen Fenstergröße.

[Referenz zum Beispiel](/de/libraries/layout/)

### Fokus-, Scroll- und Programmbefehle

Halten Sie für die Rolle den Versatz vom Fokus getrennt und erholen Sie sich nach dem Bau.

`use_element_ref.rs`

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn form(cx: &mut Scope<'_>) -> Node {
    let field = use_element_ref();
    let focus = on_press(|event| {
        field.focus(event.commands);
        field.select_all(event.commands);
    });
    view! {
        <View class="gap-2">
            <Input reference={field} placeholder="Order code" />
            <Button action={focus} label="Select code" />
        </View>
    }
}
```

**Änderungen überprüfen**

Überprüfen Sie die Fokusverschiebung mit der Schaltfläche und kehren Sie zur Listenposition zurück.

[Referenz zum Beispiel](/de/libraries/hooks/#api)

32.200 GitHub Sterne bei 2026-12-04. [Indikatorquelle](https://github.com/iced-rs/iced)

## Vergleich mit FFCrate

### Aktionsmodell

#### `iced`

Iced verknüpft Nachricht, Update und Ansicht in einem Elm-ähnlichen Anwendungszyklus.

[Projektdokumentation](https://book.iced.rs/)

#### FFCrate

Mit FFCrate können Sie auch das Update explizit lassen und ein unabhängiges Markup von Node erstellen. Das gleiche Modell kann dem Browser SSR zugeführt werden, ohne Ereignisse zu überschreiben.

[FFCrate-Dokumentation](/de/libraries/core/)

### Angebot und Beispiele

#### `iced`

Iced führt wiederverwendbare Widgets auf Desktop und Web mit Host-Setup aus.

[Projektdokumentation](https://book.iced.rs/)

#### FFCrate

FFCrate bietet einen Katalog von freigegebenen Storys für Desktops, mobile Hosts und Browser sowie eigene Build-Tools für Windows und macOS.

[FFCrate-Dokumentation](/de/libraries/storybook/)

## Ursprüngliches Verhalten erfassen

Schreiben Sie Nachrichten → Update, Abonnement und Aufgabenpaare auf. Wählen Sie einen Bildschirm mit Canvas und einem asynchronen Ergebnis mit Wettbewerbsabfragen.

## Ansicht portieren

Halten Sie das Update Rust getrennt und rufen Sie es von Scene::update auf, übertragen Sie den Baum in Node. Abonnements und Tick verbinden sich über Host-Events. Breite/Länge konvertieren Sie in explizite Ansichtsbeschränkungen.

## Daten und Host

Aufgabe auf das Arbeitspaket übertragen, die Stornierung und Idempotenz dem Eigentümer überlassen. Canvas-Primitiven übertragen sich auf Operationen und überprüfen die Ausgabe des GPU-Shaders.

## Beide Versionen vergleichen

Überprüfen Sie die Status-Trace, schließen Sie das Fenster mit einem aktiven Abonnement, das Verhalten der System-Zwischenablage und die Reihenfolge der Tastatur.

[Projektdokumentation](https://book.iced.rs/)

## Bibliotheken und Werkzeuge

- [wgpu](/de/migrate/iced/wgpu/index.md)
- [Druiden/Streifen](/de/migrate/iced/druid/index.md)
- [Winzling](/de/migrate/iced/winit/index.md)
- [iced_aw](/de/migrate/iced/iced-aw/index.md)
- [Iced Canvas](/de/migrate/iced/iced-canvas/index.md)
