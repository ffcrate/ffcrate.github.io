# Swift Concurrency - FFCrate

APIs und Standards benötigen einen Adapter

## API-Zuordnung

| Im Originalentwurf | Im FFCrate |
| --- | --- |
| `Task, TaskGroup, @MainActor` | Team und Worklet |
| `AsyncStream, withTaskCancellationHandler` | StoreSignal und Operation Generation |

## Funktion portieren

Akteursisolierung und strukturierte Absage mit Rust-Task-Eigentümern, Pass Owned Snapshots, UI-Mutation von Teilen durch Host-Events.

### Task, MainActor und Annullierung

Trennen Sie die Berechnung und die Anwendung des Ergebnisses. Übertragen Sie in der Aufgabe die gewünschten Eigendaten, lesen Sie die Ergebnisse im UI-Bereich.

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

Stornieren Sie die Gruppe, wenn Sie gehen, und öffnen Sie eine neue Kopie.

[Referenz zum Beispiel](/de/libraries/hooks/#api)

### AsyncSequence und Late Results

Organisieren Sie den Bildfluss und die Kündigungsregel. Machen Sie die Stornierung des Transports getrennt von der Filterung von Spätereignissen.

`query_result.rs`

```rust
#[derive(Default)]
struct Query<T> {
    active: u64,
    result: Option<Result<T, String>>,
}

impl<T> Query<T> {
    fn start(&mut self) -> u64 {
        self.active += 1;
        self.active
    }

    fn finish(&mut self, ticket: u64, result: Result<T, String>) -> bool {
        if self.active != ticket {
            return false;
        }
        self.result = Some(result);
        true
    }
}
```

**Änderungen überprüfen**

Nach der Stornierung ändert die Antwort den Zustand des anderen Bildschirms nicht.

## Ergebnis prüfen

Überprüfen Sie die Stornierung beim Schließen des Elternteils, gleichzeitige Anfragen und keine Hintergrundaktualisierungen der zerstörten Szene.

## Was FFCrate unterstützt

Aktoren und TaskGroup Swift werden nicht in Rust ausgeführt. Die Semantik jeder Aufgabe wird durch die Grenze definiert.

[FFCrate-Dokumentation](/de/libraries/worklets/) · [Primärquelle](https://docs.swift.org/swift-book/documentation/the-swift-programming-language/concurrency/)
