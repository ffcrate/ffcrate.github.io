# React Native Worklets FFCrate

Bibliothek · Teilabdeckung

14,081,926 npm · React-native-Worklets herunterladen für 2026-11-26 – 2026-12-02. [Indikatorquelle](https://api.npmjs.org/downloads/point/2026-11-26:2026-12-02/react-native-worklets)

## API-Zuordnung

| Im Originalentwurf | Im FFCrate |
| --- | --- |
| `createWorkletRuntime, scheduleOnRuntime` | Registriertes Programm und Worklet |
| `scheduleOnRN, runtime lifecycle` | on_worklet und ID-Operationen |

## Funktion portieren

Schreibe den Worklet-Körper mit stream-eigenen Daten in eine deterministische Funktion um, übergebe die kopierten Nachrichten und definiere das Stornierungs-, Schließungs- und Kündigungsereignis separat.

### Merkmale, Arbeiter und Nutzlast

Schreibe die Berechnung als Funktion über die übertragenen Werte um, wobei die Programmkennung in der Hostregistrierung angegeben ist.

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

Führen Sie aus zwei Kopien und überprüfen Sie, ob die Ereignisse dem gewünschten Schlüssel entsprechen.

[Referenz zum Beispiel](/de/libraries/hooks/#api)

### Abschluss, Fortschritt und Annullierung

Fortschritt/Erfolg/fehlgeschlagen/abgesagt: Sobald der Bildschirm geschlossen ist, lehnen Sie die Antworten auf die späte Start-ID ab.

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

Erstellen Sie einen zweiten Lauf und liefern Sie das erste Ergebnis zuletzt.

## Ergebnis prüfen

Streichen Sie die lange Aufgabe, schließen Sie den Bildschirm vor der Antwort und überprüfen Sie, ob im nächsten Durchlauf eine neue Kennung verwendet wird.

## Was FFCrate unterstützt

Der Stream-Satz und die freigegebenen Werte hängen vom host.JS-Code ab und die erfassten Objekte werden nicht importiert.

[FFCrate-Dokumentation](/de/libraries/worklets/) · [Primärquelle](https://docs.swmansion.com/react-native-worklets/)
