# Paketierungswerkzeug

Packe die App als portables Archiv, kleinen Online-Installer oder vollständigen Offline-Installer.

Plattformen — macOS · Windows .

Das portable Archiv enthält App und Ressourcen. Der Online-Installer lädt das signierte Paket. Der Offline-Installer bringt es mit.

Die Setup-Oberfläche zeigt die ausgewählte Quelle, den Download, die Prüfung und die Installation. Füge bei Bedarf einen Lizenztext hinzu.

## Schnellstart

Von der Wurzel des Reservatoriums

```sh
cargo run --locked --offline -p ffcrate-pack --bin ffcrate-pack -- --help
```

Die Berichterstattung zeigt die Sammelziele, Lieferformate und Signaturparameter. Das unten angegebenen Beispiel sammelt das Portable ohne Netzwerk.

## JSX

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

## Verwendung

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
            <Button key={change} action={change} label={name}/>
            <Text text={files} wrap={true} color_role={ColorRole::Secondary}/>
        </Column>
    }
}
```

## Rust API

### Formate

- [`Delivery`](/api/rust/ffcrate_pack/enum.Delivery.html) Online lädt das vorbereitete Paket herunter, offline enthält es im Inneren.
- [`Manifest`](/api/rust/ffcrate_pack/struct.Manifest.html) Konfiguration von Installer, Spiegeln und Signaturen.
- [`Manifest::decode`](/api/rust/ffcrate_pack/struct.Manifest.html#method.decode) - Zerlegt die Konfiguration aus dem Inhalt des Pakets.

### Vorbereitung der Installation

- [`read_license`](/api/rust/ffcrate_pack/fn.read_license.html) - Lies den optionalen Text der Lizenz.
- [`stage_offline`](/api/rust/ffcrate/ota/fn.stage_offline.html) Prüft das eingebaute Paket vor der Installation.

## Beschränkungen

- Die Unterschrift von natürlichen Paketen verwendet die Tools macOS oder Windows. Portable wird ohne Index auf dem Server gesammelt.
