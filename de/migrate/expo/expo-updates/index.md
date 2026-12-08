# Expo Updates / EAS Update → FFCrate

Bibliothek · Teilabdeckung

7.826.952 npm · expo-updates Downloads für 2026-11-26 – 2026-12-02. [Indikatorquelle](https://api.npmjs.org/downloads/point/2026-11-26:2026-12-02/expo-updates)

## API-Zuordnung

| Im Originalentwurf | Im FFCrate |
| --- | --- |
| `updates.url, runtimeVersion, channel` | signiertes Paket, Index und Kompatibilität |
| `EAS rollout, checkForUpdateAsync, reloadAsync` | Freigabeprüfung und Zustellungskanal |

## Funktion portieren

Veröffentliche für macOS und Windows das signierte Desktop-Paket mit Release-Index. Nutze für native Mobil-Builds den unterstützten Vertriebskanal.

### Kanäle, Versionen und Index

Definieren Sie für jeden Host eine Version des Pakets und einen Spiegel. Speichern Sie den Datenvertrag, der aktualisiert wird, separat.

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

Senden Sie einen nicht verfügbaren Spiegel und die Unterschrift eines anderen.

[Referenz zum Beispiel](/de/libraries/ota/)

### Veröffentlichung, Installation und Rollback

Trennen Sie das Desktop-Paket und die mobile Version. Bereiten Sie eine Version vor, artefaktieren, wiederherstellen und überprüfen Sie die Schaltung beim Rollback.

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

Zurück zum vorherigen Release müssen die zuvor erstellten Daten öffnen.

## Ergebnis prüfen

Installiere einen älteren Release. Schalte einen Spiegel ab, prüfe die Ablehnung einer ungültigen Signatur und teste, ob App und Daten nach fehlgeschlagener Installation erhalten bleiben.

## Was FFCrate unterstützt

EAS Update wählt ein zur Runtime-Version passendes Update. FFCrate Desktop-OTA installiert ein signiertes Paket. Definiere die Auslieferung anhand der Paketversionen.

[FFCrate-Dokumentation](/de/libraries/ota/) · [Primärquelle](https://docs.expo.dev/eas-update/introduction/)
