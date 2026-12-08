# Swift Package Manager FFCrate

Tool · Benötigen Sie einen Adapter

10.258 GitHub Sterne bei 2026-12-04. [Indikatorquelle](https://github.com/swiftlang/swift-package-manager)

## API-Zuordnung

| Im Originalentwurf | Im FFCrate |
| --- | --- |
| `Package.swift, targets, products` | Frachtpakete, Merkmale und Profile |
| `binaryTarget, resources, swift build` | ffcrate-pack und überprüfbare Freisetzung |

## Funktion portieren

Separate Swift-Ziele, Ressourcen und Plattform-Flags. Gemeinsame Rust-Module werden im Cargo-Arbeitsbereich platziert, der Swift-Host wird vom Eigentümer der Berechtigungen und Builds seiner Xcode-Ziele hinterlassen.

### Ziele, Produkte und Merkmale

Entscheiden Sie für jeden Zweck, ob der native Swift-Host bleibt oder zu Rust wechselt. Bewegen Sie den Umfang der Ressourcen und die Art des Ausgabeartefakts.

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

Überprüfen Sie das Zielpaket, die Version und die Verfügbarkeit der Ressourcen.

### Artefakte und Unterschriften

CI sollte eine Cargo-Binärdatei und gegebenenfalls eine Plattform-Shell freigeben und die Signatur und Version der Anwendung in den Ausgabedateien speichern.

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

Führen Sie eine saubere Installation aus einem neuen Artefakt durch.

[Referenz zum Beispiel](/de/libraries/pack/)

## Ergebnis prüfen

Schauen Sie sich das Xcode-Archiv mit der richtigen Architektur, den richtigen Zeichen, der richtigen Build-Nummer und den richtigen Ressourcenpfaden an.

## Was FFCrate unterstützt

Swift-Pakete sind in der Host-Bandbreite des Projekts verbunden, es gibt keine externen Laufzeitabhängigkeiten im FFCrate-Freigabegraphen.

[FFCrate-Dokumentation](/de/guides/project-structure/) · [Primärquelle](https://www.swift.org/package-manager/)
