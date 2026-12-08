# Elektron-Builder → FFCrate

Werkzeug · Teilbeschichtung

14.733 GitHub Sterne bei 2026-12-04. [Indikatorquelle](https://github.com/electron-userland/electron-builder)

## API-Zuordnung

| Im Originalentwurf | Im FFCrate |
| --- | --- |
| `electron-builder targets, nsis, dmg` | `ffcrate-pack, online/offline/portable` |
| `appId, publish, signing` | Bundle ID, signiertes Paket, OTA |

## Funktion portieren

AppId, Signaturidentität, Protokolle, Ressourcen, Installer-Hooks und Auto-Update. Sammeln Sie mit Ihrem tragbaren / Online- / Offline-Paketierer und Ihrem Signatursystem.

### Installateur und tragbare

Vergleichen Sie die Architekturen, lassen Sie dem Benutzer eine klare Installationsmethode. Sammeln Sie die Signaturkomponenten der Plattform außerhalb der Benutzeroberfläche.

`pack.rs`

```rust
use ffcrate::{ColorRole, Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let format = use_state(|| 0_usize);
    let change = on_press(|e| format.update(e, |i| (i + 1) % 3));
    let (name, files) = [
        ("Portable", "Application and assets"),
        ("Online", "Installer and mirror URLs"),
        ("Offline", "Installer, index and signed package"),
    ][*format.get()];

    view! {
        <Column gap={8.0}>
            <Text text={name} bold={true}/>
            <Text text={files} wrap={true} color_role={ColorRole::Secondary}/>
            <Button key={change} action={change} label="Next format"/>
        </Column>
    }
}
```

**Änderungen überprüfen**

Überprüfen Sie die Dateien offline und laufen Sie auf einer sauberen Maschine.

[Referenz zum Beispiel](/de/libraries/pack/)

### Signatur, Anwendungs-ID und Updates

Speichern Sie die Identität des Updates oder sorgen Sie für die Datenumstellung. Überprüfen Sie die passende Version/Plattform auf dem Artefakt.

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

Installieren Sie den vorherigen Build und aktualisieren Sie ihn mit der gleichen ID.

## Ergebnis prüfen

Überprüfen Sie das Store/Desktop-Paket, wo es unterstützt wird, installieren, aktualisieren und entfernen Sie es zuerst.

## Was FFCrate unterstützt

Elektronenzielrezepte, Linux und Installationshaken werden nicht importiert.

[FFCrate-Dokumentation](/de/libraries/pack/) · [Primärquelle](https://www.electron.build/)
