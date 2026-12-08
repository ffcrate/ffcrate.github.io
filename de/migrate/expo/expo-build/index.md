# EAS Build / Submit / Workflows → FFCrate

Service · Teilabdeckung

## API-Zuordnung

| Im Originalentwurf | Im FFCrate |
| --- | --- |
| `eas.json, Build Profiles` | Cargo-Profil, BuildProperties, Systemsignatur |
| `EAS Submit, Workflows` | ffcrate-pack und CI Teams |

## Funktion portieren

Übertragen Sie die Variablen und Artefakte jedes eas.json-Profils in CI. Sammeln Sie die Veröffentlichung von Cargo, legen Sie die mobilen Hostparameter in Manifesten fest und unterschreiben Sie bei den Plattformen.

### Profile und Abhängigkeiten

Übertragen des Build-Profils auf explizite Plattform-/Signierungs-/Features-Sets. Installationsartefakte werden separat für den Host überprüft.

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

Überprüfen Sie das Paket mit der gewählten Plattform und Version.

### Outputpakete und CI

Dev/Release in separaten Schritten sammeln, signieren und an den Plattformkanal senden.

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

Vergleichen Sie die Größe und Zusammensetzung der Artefakte und der Installation ohne Netzwerk.

[Referenz zum Beispiel](/de/libraries/pack/)

## Ergebnis prüfen

Installieren Sie das Artefakt auf einer sauberen Maschine, überprüfen Sie den zweiten Build auf dem ersten und vergleichen Sie den Inhalt offline / online / portabel.

## Was FFCrate unterstützt

Verpackungs- und On-Premise-Tools sind verfügbar. Assemblage Farm Service, Stock Feed und Release Workflows werden separat angepasst.

[FFCrate-Dokumentation](/de/libraries/pack/) · [Primärquelle](https://docs.expo.dev/build/introduction/)
