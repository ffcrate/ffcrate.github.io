# Tauri Updater FFCrate

Bibliothek · Teilabdeckung

1521.216 Downloads von npm · @tauri-apps/plugin-updater für 2026-11-26 – 2026-12-02. [Indikatorquelle](https://api.npmjs.org/downloads/point/2026-11-26:2026-12-02/@tauri-apps/plugin-updater)

## API-Zuordnung

| Im Originalentwurf | Im FFCrate |
| --- | --- |
| `pubkey, update endpoint, signature` | ffcrate-ota, Spiegel und signiertes Paket |
| `check, downloadAndInstall` | Vorbereitung, Installation und Wiederherstellung von Freisetzungen |

## Funktion portieren

Übertragen Sie den öffentlichen Schlüssel, die Release-Kanäle, die Versionsrichtlinie und die Verfügbarkeit des Spiegels in einen signierten FFCrate-Index. Verwenden Sie eine separate First-Switch-Kette von Tauri in ein neues Paket.

### Metadaten, URL und Verifizierung

Bilden Sie einen neuen Index und Schlüssel für den ausgewählten Kanal, der Versionsname und die Plattform müssen mit dem verfügbaren Artefakt übereinstimmen.

`ota.rs`

```rust
use ffcrate::{ColorRole, Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let checked = use_state(|| false);
    let check = on_press(|e| checked.update(e, |value| !value));
    let mirrors = [
        ("Primary", None),
        ("Mirror 1", Some([1, 3, 0])),
        ("Mirror 2", Some([1, 10, 0])),
    ];
    let installed = [1, 2, 0];
    let result = mirrors
        .iter()
        .filter_map(|(name, version)| version.filter(|v| *v > installed).map(|v| (name, v)))
        .max_by_key(|(_, version)| *version);
    let status = match result {
        Some((mirror, [major, minor, patch])) if *checked.get() => {
            format!("{major}.{minor}.{patch} · {mirror}")
        }
        _ => String::from("Installed 1.2.0"),
    };

    view! {
        <Column gap={8.0}>
            <Text text={status} color_role={ColorRole::Positive}/>
            <Text wrap={true} text="Primary source unavailable · two mirrors"/>
            <Button key={check} action={check} label="Compare versions"/>
        </Column>
    }
}
```

**Änderungen überprüfen**

Überprüfen Sie die Wahl zwischen zwei Spiegeln und einer schlechten Signatur.

[Referenz zum Beispiel](/de/libraries/ota/)

### Installation, Fortschritt und Fallback

Konfigurieren Sie Rollback-Richtlinien und Schemaübergänge getrennt vom Paketladen. Zeigen Sie einen Fehler an, wenn Sie die neue Version nicht anwenden können.

`release_input.rs`

```rust
use std::path::Path;

struct Release<'a> {
    platform: &'a str,
    version: &'a str,
    signed_bundle: &'a Path,
}

fn accept(manifest: &Release<'_>, expected_platform: &str) -> Result<(), &'static str> {
    if manifest.platform != expected_platform || manifest.version.is_empty() {
        return Err("release does not match the selected platform");
    }
    if !manifest.signed_bundle.is_file() {
        return Err("missing signed bundle");
    }
    Ok(())
}
```

**Änderungen überprüfen**

Stoppen Sie mitten im Download und überprüfen Sie, ob Sie die alte Version öffnen.

## Ergebnis prüfen

Führen Sie ein normales Upgrade, einen Anmeldefehler, einen Netzwerkfehler und ein Rollback beim Neustart durch.

## Was FFCrate unterstützt

Manifeste und Signaturschemata sind unterschiedlich. Das Aktualisieren von Linux erfordert einen vorhandenen Host.

[FFCrate-Dokumentation](/de/libraries/ota/) · [Primärquelle](https://v2.tauri.app/plugin/updater/)
