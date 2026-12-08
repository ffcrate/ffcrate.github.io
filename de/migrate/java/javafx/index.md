# JavaFX / OpenJFX → FFCrate

UI-Tulkit · Teilbeschichtung

3.315 GitHub-Sterne bei 2026-12-04. [Indikatorquelle](https://github.com/openjdk/jfx)

## API-Zuordnung

| Im Originalentwurf | Im FFCrate |
| --- | --- |
| `FXMLLoader, @FXML, ObservableValue` | `View, Node, Scope` |
| `Platform.runLater, Task, Service` | Worklet, Action und Fortschritt |

## Funktion portieren

Verwandeln Sie einen FXML-Controller in Szene, Eigenschaften/Bindungen in berechenbare Werte und Ereignisse, ObservableList in Tastenzeilen. Wählen Sie JavaFX CSS und Szenenübergänge.

### FXML, Bindung und Kontrolle

Den Zustand aus dem FXML-Controller extrahieren: Obligatorische Eigenschaften und Child-Inhalte werden an die Bildschirmfunktion übertragen.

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

Überprüfen Sie den Modus ohne Child-Element und die fertige Version.

### UI Flow und asynchrone Aufgabe

Die Berechnung erfolgt off-stage. Der Fortschritt und das Ergebnis werden auf den UI-Prozessor angewendet, die Stornierung gehört zur Instanz der Operation.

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

Überprüfen Sie den Eintrag während einer schweren Operation und das Fenster schließen.

[Referenz zum Beispiel](/de/libraries/hooks/#api)

## Ergebnis prüfen

Überprüfen Sie den ursprünglichen Fokusbesitzer, die Größenberechnung, die Bühnenmodale und die Bearbeitung der Ereignisreihenfolge.

## Was FFCrate unterstützt

FXML-Bootloader und JavaFX-Szenengraph sind nicht in FFCrate enthalten.

[FFCrate-Dokumentation](/de/libraries/core/) · [Primärquelle](https://openjfx.io/openjfx-docs/)
