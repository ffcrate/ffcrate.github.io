# Elektron → FFCrate

Verfolge Anfragen des Renderers über Preload und IPC, bevor du das erste Fenster portierst.

## API-Zuordnung

| Im Originalentwurf | Im FFCrate |
| --- | --- |
| `BrowserWindow, nativeTheme, BrowserView` | WindowSpec, Stage und WebView |
| `main, renderer, preload, ipcMain.handle` | Typisierte Aktion und die WebView-Grenze |
| React, Vue oder DOM im Renderer | `view!, Node, Scope` |
| `app.getPath, electron-store` | ffcrate-files , Speicher, Schemaprüfung |
| `electron-builder, autoUpdater` | `ffcrate-pack, ffcrate-ota` |

## Funktion portieren

Verschieben Sie einen Bildschirm zu den gleichen Eingabedaten.

### BrowserWindow und Anwendungsfenster

Betonen Sie Fenster, Status und Ihr Menü. Inhalte, die von Chromium abhängen, lassen Sie es zuerst in einer isolierten WebView.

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

Öffnen Sie das zweite Fenster und überprüfen Sie das Thema, die Größen und die Schwerpunktbereiche.

[Referenz zum Beispiel](/de/libraries/desktop/)

### IPC, Preload und Befehle

Compare the operation after the host has verified the sender and decoded the payload. Pass a nonnegative integer to each implementation.

```javascript
function openOrder(id) {
  if (id === 0) throw new Error("Invalid order");
  return `Order ${id}`;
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

Invoke the operation with 42 and 0. Check the resulting label and the error.

### Übertragung von Renderer-Komponenten

Wählen Sie eine Anleitung zur ursprünglichen Benutzeroberfläche, verschieben Sie eine Route, speichern Sie Berechtigungen und arbeitende Hauptprozesshandler, bis die entsprechende Grenze ersetzt ist.

`composition.rs`

```rust
use ffcrate::{Node, view};

fn order_row(title: &str, urgent: bool) -> Node {
    view! {
        <Row class="items-center gap-2">
            <Text text={title}/>
            {if urgent { <Text text="Urgent"/> }}
        </Row>
    }
}
```

**Änderungen überprüfen**

Überprüfen Sie den gleichen Bildschirm auf macOS / Windows mit einer Tastatur und einem Thema.

### Dateien, Aufteilung der Rechte und Einstellungen

Kopieren Sie die Anwendungsdaten durch ein versioniertes Format, übertragen Sie die Geheimnisse und Einstellungen des Benutzers mit verschiedenen Adaptern.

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

Überprüfen Sie den Start ohne Einstellungen Datei, inkompatible Version und Benutzermigration.

### Package, Installer und Autoupdater

Sammeln Sie das tragbare Gerät und das Installationsprogramm, überprüfen Sie die Systemsignatur und den Pfad der Benutzerdaten. Auto-Update nach Installationstests.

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

Führen Sie eine saubere Installation durch und aktualisieren Sie dann von der alten Version.

[Referenz zum Beispiel](/de/libraries/pack/)

124.287 GitHub-Sterne bei 2026-12-04. [Indikatorquelle](https://github.com/electron/electron)

## Vergleich mit FFCrate

### Anwendungshost

#### `Electron`

Elektronen trennen Haupt-, Vorlast- und Renderer und versorgen die Chrom-Umgebung.

[Projektdokumentation](https://www.electronjs.org/docs/latest/tutorial/process-model)

#### FFCrate

Das native FFCrate-Fenster zeichnet über den Host einen Rust-Baum. Szenenlogik und Plattformbefehle können direkt oder über eine typisierte Schnittstelle verknüpft werden.

[FFCrate-Dokumentation](/de/libraries/desktop/)

### Lieferung von Desktop-Versionen

#### `Electron`

Electron verwendet sein Verpackungs-Toolkit für Artefakte und Installateure.

[Projektdokumentation](https://www.electron.build/)

#### FFCrate

FFCrate stellt tragbare, Online- und Offline-Varianten aus einem einzigen Projekt zusammen: Packer und Installationsbildschirm bauen auf einem eigenen SDK auf.

[FFCrate-Dokumentation](/de/libraries/pack/)

## Ursprüngliches Verhalten erfassen

Haupt-/Preload-/Renderer-Inventar, BrowserWindow, IPC, Menü-, Push- und Dateirechte. Sichern Sie den Speicher- und vorhandenen Update-Kanal.

## Ansicht portieren

Ersetzen Sie BrowserWindow durch ein natives FFCrate-Fenster, speichern Sie Dateiauswahl/Systemereignisse von außen. Bewegen Sie eine Route. Lassen Sie Inhalte mit dem DOM API in isolierter WebView.

## Daten und Host

Wählen Sie eine strikt eingegebene Befehlsgrenze. Konvertieren Sie den Benutzerspeicher unter einer Kopie Ihres Profils. Signatur und Auto-Update migrieren Sie in einem separaten Release mit einem Rollback.

## Beide Versionen vergleichen

Überprüfen Sie die zweite Instanz, OS open-file, Links, und starten Sie neu, installieren und speichern Sie Ihr Benutzerprofil.

[Projektdokumentation](https://www.electronjs.org/docs/latest/tutorial/process-model)

## Bibliotheken und Werkzeuge

- [Playwright](/de/migrate/electron/playwright/index.md)
- [electron-builder](/de/migrate/electron/electron-builder/index.md)
- [electron-store](/de/migrate/electron/electron-store/index.md)
- [electron-log](/de/migrate/electron/electron-log/index.md)
- [Tauri Updater](/de/migrate/electron/tauri-updater/index.md)
