# WorkManager FFCrate

Bibliothek · Teilabdeckung

## API-Zuordnung

| Im Originalentwurf | Im FFCrate |
| --- | --- |
| `Worker, WorkRequest, Constraints` | Host Planner und Worklet für den Prozess |
| `enqueueUniqueWork, ExistingWorkPolicy, retry` | Nachhaltige ID, Checkpoint und Wiederholung |

## Funktion portieren

Verknüpfen Sie Arbeit mit OS-Aufgaben, Downloads zu ffcrate-transfer, wiederholen Sie ohne Nebenwirkungen eine permanente Task-ID.

### Durchführung und Planung

Übertragen Sie die Aufgaben des aktiven Prozesses auf das explizit abgebrochene Programm.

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

Vergleichen Sie das Verhalten, wenn das Netzwerk getrennt ist und der Prozess gestoppt wurde.

[Referenz zum Beispiel](/de/libraries/hooks/#api)

### Einzigartige Aufgaben und Wiederholungen

Notieren Sie sich die KEEP/REPLACE-Richtlinie und den Zwischenzustand.

`versioned_import.rs`

```rust
use std::collections::BTreeMap;

#[derive(Default, Debug, PartialEq, Eq)]
struct Preferences {
    compact: bool,
    limit: u32,
}

fn read_export(fields: &BTreeMap<String, String>) -> Result<Preferences, &'static str> {
    if fields.get("version").map(String::as_str) != Some("1") {
        return Err("unsupported export version");
    }
    Ok(Preferences {
        compact: fields
            .get("compact")
            .ok_or("missing compact")?
            .parse()
            .map_err(|_| "invalid compact flag")?,
        limit: fields
            .get("limit")
            .ok_or("missing limit")?
            .parse()
            .map_err(|_| "invalid page limit")?,
    })
}
```

**Änderungen überprüfen**

Neustart nach Teilverarbeitung und Überprüfung auf Idempotenz.

## Ergebnis prüfen

Überprüfen Sie das Netzwerk, Batteriebeschränkungen, verzögerte Inbetriebnahme und Wiederherstellung nach dem Tod des Prozesses.

## Was FFCrate unterstützt

Ketten und beobachtbare WorkInfo benötigen einen Application Owner und Speicher.

[FFCrate-Dokumentation](/de/libraries/worklets/) · [Primärquelle](https://developer.android.com/develop/background-work/background-tasks/persistent)
