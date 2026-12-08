# OTA-Updates

Prüfe HTTPS-Spiegel und installiere nach der Signaturprüfung den neuesten kompatiblen Release.

Plattformen — macOS · Windows .

Der Updater prüft den signierten Release-Index, Paketkompatibilität und Datei-Hash. Veröffentliche Index und Paket auf GitHub Releases, GitHub Pages oder einem anderen HTTPS-Spiegel.

Der Desktop-Updater installiert ein vollständiges systemseitig signiertes Paket. Die Formate sind PKG für macOS und MSIX für Windows.

## Schnellstart

macOS oder Windows · aus der Wurzel des Reservators

```sh
cargo run --locked --offline -p ffcrate-gallery
```

Klicken Sie auf Check for updates, dann Download and verify. Das eingebauten Testmodus überprüft die Unterschrift auf lokaler Fixture.

## JSX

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

## Verwendung

```rust
use ffcrate::{Node, component, hooks::Scope, view};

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
            <Text text={status}/>
            <Button key={check} action={check} label="Check fixture"/>
        </Column>
    }
}
```

## Rust API

### Konfiguration und Überprüfung

- [`Config`](/api/rust/ffcrate/ota/struct.Config.html) App, Kanal, Version, Spiegel und feste Tasten.
- [`Updater::check`](/api/rust/ffcrate/ota/struct.Updater.html#method.check) - Prüft die Indizes und wählt die Version aus.
- [`Check`](/api/rust/ffcrate/ota/struct.Check.html) Mirror Ergebnisse und ein kompatibles Angebot.
- [`Version`](/api/rust/ffcrate/ota/struct.Version.html) - Vergleichbare Version des Releases.

### Paket und Installation

- [`Offer::stage`](/api/rust/ffcrate/ota/struct.Offer.html#method.stage) Laden Sie das Paket herunter und prüfen Sie die signierten Metadaten.
- [`stage_offline`](/api/rust/ffcrate/ota/fn.stage_offline.html) - Prüft das bereits angehängte installierte Installationsprogramm.
- [`StagedUpdate`](/api/rust/ffcrate/ota/struct.StagedUpdate.html) Paket vor der Systeminstallation überprüft.
- [`InstallProgress`](/api/rust/ffcrate/ota/enum.InstallProgress.html) - Installationsschritte, die in der Benutzeroberfläche angezeigt werden können.

## Beschränkungen

- macOS stellt System PKG, Windows registriert MSIX. Unterschrift OTA und Unterschrift des natürlichen Installationspakets beteiligt sich an verschiedenen Prüfungen.
