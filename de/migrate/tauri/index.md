# Tauri → FFCrate

Wähle, welche WebView-Inhalte bleiben, und ordne die Befehle an den Rust-Host zu.

## API-Zuordnung

| Im Originalentwurf | Im FFCrate |
| --- | --- |
| `Tauri WebView, React/Vue frontend` | Szene und WindowSpec, ffcrate-webview |
| `invoke, #[tauri::command], managed State` | Aktion, Dienste, verifizierte Nachrichten |
| `Tauri plugin, permissions` | Systempakete und Anfrage/Antwort |
| `Tauri Store, appDataDir` | Store, ffcrate-files, versionierte Importe |
| `tauri build, updater, plugin store` | ffcrate-pack vom OTA-Index signiert |

## Funktion portieren

Verschieben Sie einen Bildschirm zu den gleichen Eingabedaten.

### WebView, Window und UI

Wählen Sie Skripte aus, die als gemeinsam genutzte Knoten ausgedrückt werden können.

`desktop.rs`

```rust
use ffcrate::{GlobalId, Node, WindowSpec, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let presented = use_state(|| false);
    let toggle = on_press(|e| presented.update(e, |value| !value));
    let spec = WindowSpec::new("Project inspector", "inspector", 520, 370).custom_chrome(true);

    let window = if *presented.get() {
        view! {
            <Dialog id={GlobalId::new(36)} title={spec.title} on_dismiss={toggle}>
                <Text text={format!("{} × {} · /{}", spec.width, spec.height, spec.route)}/>
            </Dialog>
        }
    } else {
        view! { <Spacer/> }
    };
    view! {
        <Column gap={9.0}>
            <Text text="Secondary window route: inspector" wrap={true}/>
            <Button key={toggle} action={toggle} label="Show window"/>
            {window}
        </Column>
    }
}
```

**Änderungen überprüfen**

Schauen Sie sich die regulären Fenster, Verfügbarkeit und separate integrierte Seite an.

[Referenz zum Beispiel](/de/libraries/desktop/)

### Teams, Staat und Fähigkeiten

Compare the Rust operation registered with the host. Both return an order label for a positive ID and an error for zero.

```rust
#[tauri::command]
fn open_order(id: u64) -> Result<String, String> {
    if id == 0 { return Err("Invalid order".into()); }
    Ok(format!("Order {id}"))
}
```

`validated_order.rs`

```rust
fn open_order(id: u64) -> Result<String, &'static str> {
    (id > 0)
        .then(|| format!("Order {id}"))
        .ok_or("Invalid order")
}
```

**Änderungen überprüfen**

Supply 42 and 0 to both operations. Check the returned text and the validation error.

### Plugins und native Queries

Markieren Sie den Vorgang, die unterstützten Hosts und die erforderlichen Berechtigungen.

`system_capability.rs`

```rust
use ffcrate::system::{Operation, Reply, Request, Status};

fn capabilities(action_id: u64) -> Request {
    Request::capabilities(action_id)
}

fn result(encoded: &str, operation: Operation) -> Result<bool, String> {
    let reply = Reply::decode(encoded).ok_or("Invalid host reply")?;
    if reply.status != Status::Ready {
        return Err(reply
            .message()
            .unwrap_or("Operation unavailable")
            .to_owned());
    }
    Ok(reply.supports(operation))
}
```

**Änderungen überprüfen**

Überprüfen Sie auf nicht verfügbare Fähigkeit und kehrt nach Systemaktion zurück.

### Speichern, Einstellungen und Benutzerdaten

Entfernen Sie den Export von Schlüsseln, lassen Sie die gewünschten Werte im alten Speicher vor dem Überprüfen. Versionieren Sie das neue Format.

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

Überprüfen Sie die unbekannte Version, reimportieren und werten Sie mit Unicode.

### Verpacken und Signieren von Updates

Trennen Sie die Anwendungs-ID, die Signaturschlüssel und die reguläre Freigabe und speichern Sie einen regulären Wiederherstellungspfad für das beschädigte Artefakt.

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

Überprüfen Sie zwei Spiegel, falsche Signatur und Rollback.

[Referenz zum Beispiel](/de/libraries/ota/)

113.498 GitHub-Sterne bei 2026-12-04. [Indikatorquelle](https://github.com/tauri-apps/tauri)

## Vergleich mit FFCrate

### Window und Boundary UI

#### `Tauri`

Tauri verbindet das Webinterface im WebView-System mit Rust-Befehlen.

[Projektdokumentation](https://v2.tauri.app/concept/architecture/)

#### FFCrate

Beschreiben Sie die FFCrate-Schnittstelle und das Domänenmodell mit gängigen Rust-Typen für natives Canvas.

[FFCrate-Dokumentation](/de/libraries/desktop/)

### Aktualisierung des Anhangs

#### `Tauri`

Tauri Updater überprüft die Signatur des Artefakts und verwendet Plattformpakete.

[Projektdokumentation](https://v2.tauri.app/plugin/updater/)

#### FFCrate

FFCrate prüft den signierten Index und das Paket, kann die neueste Version aus mehreren Spiegeln auswählen. GitHub Releases oder Pages eignen sich als Dateiverteilung.

[FFCrate-Dokumentation](/de/libraries/ota/)

## Ursprüngliches Verhalten erfassen

Listenaufruf, Funktionen, Windows, Plugin-Befehle, Dateiprotokoll und IPC. Definieren Sie, was Sie von Linux, Desktop und mobilem Host benötigen.

## Ansicht portieren

Wählen Sie das native FFCrate-Fenster oder die Webroute aus. Betten Sie den HTML-abhängigen Teil als WebView mit explizitem RPC ein. Übertragen Sie die verbleibenden Fenster in Application und WindowCommand.

## Daten und Host

Rust-Befehle über Dienste wiederverwenden und den IPC-Edge reduzieren. die Rechte auf der API-Ebene einschränken, die Benutzerordner, Formate und Signatur des Pakets speichern.

## Beide Versionen vergleichen

Überprüfen Sie für jedes Fenster Drag / Drop, Schließen, Deep Links, RPC-Versionsfehlanpassung und WebView-Sicherheitsmodell.

[Projektdokumentation](https://v2.tauri.app/concept/architecture/)

## Bibliotheken und Werkzeuge

- [Tauri-Befehle / WebView](/de/migrate/tauri/tauri/index.md)
- [Playwright](/de/migrate/tauri/playwright/index.md)
- [Tauri Dialog](/de/migrate/tauri/tauri-dialog/index.md)
- [Tauri Updater](/de/migrate/tauri/tauri-updater/index.md)
- [Tauri Shell / Beiwagen](/de/migrate/tauri/tauri-plugin-shell/index.md)
- [Tauri Store](/de/migrate/tauri/tauri-store/index.md)
