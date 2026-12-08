# Tauri Shell / Beiwagen → FFCrate

Bibliothek · Benötigt einen Adapter

828.634 npm · @tauri-apps/plugin-shell Downloads für 2026-11-26 – 2026-12-02. [Indikatorquelle](https://api.npmjs.org/downloads/point/2026-11-26:2026-12-02/@tauri-apps/plugin-shell)

## API-Zuordnung

| Im Originalentwurf | Im FFCrate |
| --- | --- |
| `Command.create, shell permissions` | typisierte Genehmigungsliste und Nutzlastprüfung |
| `Child, stdout events, kill` | Begrenzte Nachrichten Arbeiter und Stop |

## Funktion portieren

Erfinden Sie Befehle und Lifecycle-Seitenwagen. Wählen Sie Worklets für Anwendungsaufgaben aus, lassen Sie einen separaten Prozess mit dem getippten Allowlist-Protokoll beim Host.

### Befehle und überprüfbare Parameter

Erlaubte Operationen können explizite Typen und Argumente erhalten, die Ausführung des Sidecars muss dem nativen Anwendungsadapter überlassen werden.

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

Senden Sie eine unbekannte Methode und einen Wert des falschen Typs.

### Auszahlungsfluss, Stornierung und Lebensdauer

Verknüpfen Sie den Prozess mit der Operation und dem Eigentümer. Begrenzen Sie separat die Größe der Ausgabe und die Abschlussmethode, wenn Sie das Fenster schließen.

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

Schließen Sie das Fenster während eines aktiven Prozesses und prüfen Sie, ob keine verspätete Aktualisierung erfolgt.

[Referenz zum Beispiel](/de/libraries/hooks/#api)

## Ergebnis prüfen

Überprüfen Sie Sidecar-Schließung, Timeout, Neustart und Ablehnung unerwarteter Argumente.

## Was FFCrate unterstützt

Es gibt kein gemeinsames Plugin API-Befehle und Sidecar-Lieferung kompatibel mit Tauri in der FFCrate.

[FFCrate-Dokumentation](/de/libraries/worklets/) · [Primärquelle](https://v2.tauri.app/plugin/shell/)
