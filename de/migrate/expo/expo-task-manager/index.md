# Expo TaskManager / BackgroundTask → FFCrate

Bibliothek · Teilabdeckung

3.134.578 npm · expo-task-manager downloads für 2026-11-26 – 2026-12-02. [Indikatorquelle](https://api.npmjs.org/downloads/point/2026-11-26:2026-12-02/expo-task-manager)

## API-Zuordnung

| Im Originalentwurf | Im FFCrate |
| --- | --- |
| `TaskManager.defineTask, BackgroundTask` | Worklet und Host Registrierung |
| `task payload, unregisterTaskAsync` | Transaktionsprotokoll |

## Funktion portieren

Legen Sie die Aufgabentypen fest und melden Sie sich zu Beginn des Prozesses an. Verwenden Sie das Betriebssystem für periodische Arbeiten, zum Download unter Suspendierung - OS Handoff ffcrate-transfer , für Prozessaufgaben - Worklets.

### Registrierung und Umsetzung

Berechnung innerhalb des Prozessregisters unter ID. Periodisches Wake-up plant das Betriebssystem nach begrenzten Regeln, speichern Sie es für den Plattformadapter.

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

Unterscheiden Sie zwischen Prozesspause, Bildschirmschließung und Anwendungsabbruch.

[Referenz zum Beispiel](/de/libraries/hooks/#api)

### Zurückgestellte Daten und Wiederherstellung

Notieren Sie sich die Version, die ID und den Checkpoint der Aufgabe, bevor Sie sie in das Betriebssystem übertragen.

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

Starten Sie während des Vorgangs neu und stellen Sie sicher, dass es keine doppelte Aufzeichnung gibt.

## Ergebnis prüfen

Überprüfen Sie den Neustart, die Stornierung, den Neustart oder den Neustart, den Hintergrundstart und das Debuggen auf einem echten Gerät.

## Was FFCrate unterstützt

Die Entscheidung für den Start wird vom Betriebssystem getroffen. Es gibt keine universelle Garantie für Intervall oder Betrieb nach erzwungener Beendigung.

[FFCrate-Dokumentation](/de/libraries/worklets/) · [Primärquelle](https://docs.expo.dev/versions/latest/sdk/background-task/)
