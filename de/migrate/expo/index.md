# Expo → FFCrate

Behalte Routennamen bei und prüfe für jedes Expo-Modul Host-Funktion und Berechtigung.

## Migration examples

- [Choose and preview a photo](/de/migrate/expo/pick-photo/index.md)

## API-Zuordnung

| Im Originalentwurf | Im FFCrate |
| --- | --- |
| `app/[id].tsx, Stack, useLocalSearchParams` | `file_routes!, LayoutMatch, NavigationStack` |
| `View, Text` | `View, Node, Scope` |
| `app.json, plugins, usePermissions` | `BuildProperties, Request::capabilities, PermissionStatus` |
| `CameraView, onBarcodeScanned` | `Camera::open, scan, close` |
| `expo-file-system, expo-sqlite, SecureStore` | `ffcrate-files, ffcrate-db, ffcrate-secrets` |
| `TaskManager, BackgroundTask` | `Worklet, native scheduler` |
| `eas.json build profile, EAS Submit` | `Cargo, BuildProperties, ffcrate-pack` |
| `EAS Update, runtimeVersion` | `ffcrate-ota, signed package` |

## Funktion portieren

Verschieben Sie einen Bildschirm zu den gleichen Eingabedaten.

### Dateibasierte Routen, Parameter und Layouts

Read the matched id from your route table. Both pages format positive decimal IDs in JavaScript's safe integer range.

```tsx
import { useLocalSearchParams } from "expo-router";
import { Text } from "react-native";

export default function OrderPage() {
  const { id } = useLocalSearchParams<{ id: string }>();
  const number = Number(id);
  const valid = /^\+?\d+$/.test(id) && Number.isSafeInteger(number) && number > 0;
  return <Text>{valid ? "Order " + number : "Order not found"}</Text>;
}
```

`positive_order.rs`

```rust
fn positive_order(id: &str) -> ffcrate::Node {
    let title = id
        .parse::<u64>()
        .ok()
        .filter(|n| (1..=9_007_199_254_740_991).contains(n))
        .map_or_else(|| "Order not found".into(), |id| format!("Order {id}"));
    ffcrate::view! { <Text text={title}/> }
}
```

**Änderungen überprüfen**

Open /orders/42 and an invalid ID. Verify Order 42 and Order not found respectively.

### Einen Bildschirm portieren

Portiere die React-Native-Ansichten und den Bildschirmzustand. Behalte während der Migration die Einstiegsroute, damit du Bildschirm für Bildschirm wechseln kannst.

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

Vergleiche Text, Buttons und verfügbare Aktionen unter Android, iOS und im Web.

### Berechtigungen und native Konfiguration

Liste die Manifesteinträge, Entitlements und Plist-Schlüssel jedes Config-Plugins auf. Prüfe sie beim nativen Build. Steuere die Oberfläche anhand des Berechtigungsstatus zur Laufzeit.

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

Teste Neuinstallation, Verweigerung und eine vom Host nicht unterstützte Operation. Prüfe die Oberfläche nach einer erneuten Anfrage.

### Kameravorschau und Barcode-Scan

Lass den Bildschirm die Kamerasitzung verwalten und behalte den Schlüssel der Vorschau. Behandle Scan-Ergebnisse als Bildschirmaktionen und schließe die Sitzung beim Verlassen.

`camera.rs`

```rust
use ffcrate::{
    media::{Barcode, BarcodeFormat, Camera, Facing},
    system::{Reply, Request},
};

fn open_preview() -> Request {
    Camera(101).open(201, Facing::Back)
}

fn scan_once() -> Request {
    Camera(101).scan(202, &[BarcodeFormat::Qr])
}

fn read_scan(reply: &Reply) -> Option<String> {
    Barcode::from_reply(reply)?
        .into_iter()
        .next()
        .map(|code| code.value)
}

fn leave_screen() -> Request {
    Camera(101).close(203)
}
```

**Änderungen überprüfen**

Scanne einen QR-Code. Verlasse den Bildschirm vor Abschluss eines zweiten Scans und prüfe, ob die Kamera freigegeben wird.

### Dateien, SQLite und sicherer Speicher

Plane getrennte Umzüge für Benutzerdateien, SQLite-Datensätze und Geheimnisse. Prüfe Schemaversionen und teste den Import vor der Umstellung auf den neuen Speicher.

`sql.rs`

```rust
#[cfg(feature = "db")]
use ffcrate::db::{
    Connection, Error, Migration,
    query::{Column, Table},
};

#[cfg(feature = "db")]
const ORDERS: Table = Table::new("orders");
#[cfg(feature = "db")]
const ID: Column<i64> = ORDERS.column("id");
#[cfg(feature = "db")]
const TITLE: Column<String> = ORDERS.column("title");

#[cfg(feature = "db")]
fn import_order(db: &mut Connection, id: i64, title: &str) -> Result<(), Error> {
    db.migrate(&[Migration {
        version: 1,
        sql: "CREATE TABLE orders (id INTEGER PRIMARY KEY, title TEXT NOT NULL);",
    }])?;
    let update = ORDERS.update(ID.eq(id), [TITLE.set(title)]);
    let insert = ORDERS.insert([ID.set(id), TITLE.set(title)]);
    db.transaction(|db| {
        if db.apply(&update)? == 0 {
            db.apply(&insert)?;
        }
        Ok(())
    })
}

#[cfg(feature = "db")]
fn lookup(db: &mut Connection, id: i64) -> Result<Option<String>, Error> {
    let order_title = ORDERS.query().filter(ID.eq(id)).select(TITLE);
    Ok(db.fetch(&order_title)?.into_iter().next())
}
```

**Änderungen überprüfen**

Importiere eine Datenkopie des vorigen Releases zweimal. Vergleiche die Datensatz-IDs und prüfe, dass der zweite Import keine Duplikate erzeugt.

### Hintergrundarbeit und App-Unterbrechung

Nutze `Worklet` für Arbeit in der laufenden App. Verwende für die Ausführung nach dem Suspendieren einen unterstützten System-Scheduler oder eine Transfer-API und speichere den Aufgabenstatus dauerhaft.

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

Brich eine Aufgabe in der aktiven App ab. Wechsle auf jedem unterstützten Betriebssystem in den Hintergrund und prüfe, ob die vom System verwaltete Operation fortgesetzt wird.

[Referenz zum Beispiel](/de/libraries/hooks/#api)

### Build-Profile und Installer

Ordne jedem Profil eine Plattform, Signaturidentität und Paketinhalt zu. Baue mit Cargo und führe Desktop-Paketierung oder Store-Einreichung als eigenen Release-Schritt aus.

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

Installiere das Offline-Paket bei deaktiviertem Netzwerk. Starte die App und vergleiche die Version mit dem gewählten Release.

[Referenz zum Beispiel](/de/libraries/pack/)

### Update-Kanäle und Paketsignatur

Veröffentliche signierte Pakete für macOS und Windows und konfiguriere die Spiegelserver des Kanals. Liefere ausführbaren Mobilcode über den Distributionskanal der Plattform aus.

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

Schalte einen Spiegelserver ab, probiere ein Paket mit ungültiger Signatur und unterbrich eine Installation. Prüfe, ob sich die App weiterhin starten lässt.

[Referenz zum Beispiel](/de/libraries/ota/)

53.983 GitHub-Sterne bei 2026-12-04. [Indikatorquelle](https://github.com/expo/expo)

## Vergleich mit FFCrate

### Strecken

#### `Expo`

Expo Router erstellt Seiten und Navigation aus Dateien, unterstützt Deep Links und eine gemeinsame Route für mobile und Web-Hosts.

[Projektdokumentation](https://docs.expo.dev/router/introduction/)

#### FFCrate

FFCrate verbindet die Dateiroute mit Rust In einer Bildschirminstanz kann der Zustand eingegeben und gespeichert werden. Storybook für verschiedene Gastgeber.

[FFCrate-Dokumentation](/de/libraries/routing/)

### Lieferung des Desktops

#### `Expo`

EAS Build erzeugt Anwendungsdateien. EAS Update verteilt JavaScript und Ressourcen an Builds mit kompatibler Runtime-Version.

[Projektdokumentation](https://docs.expo.dev/eas-update/introduction/)

#### FFCrate

Unter macOS und Windows lädt und prüft FFCrate OTA das vollständige signierte Desktop-Paket. Verteilt wird als portables Paket, Online- oder Offline-Installer.

[FFCrate-Dokumentation](/de/libraries/ota/)

### OS-Module

#### `Expo`

Expo-Module bieten JavaScript-APIs für Geräte, Auflösungen und Medien.

[Projektdokumentation](https://docs.expo.dev/versions/latest/)

#### FFCrate

FFCrate bietet Rust-Methoden und typisierte Antworten von nativen Hosts. BuildProperties überprüft die Einträge in Manifesten und das Web-Ziel kann die verfügbaren Browserfunktionen auswählen.

[FFCrate-Dokumentation](/de/api/#ffcrate-build-properties)

## Ursprüngliches Verhalten erfassen

Nehmen Sie eine Liste von expo*-Modulen, app.config, config-Plugins, zugehörigen Domains und EAS-Profilen. Schreiben Sie separat auf, was nur im Entwicklungs-Build wirklich funktioniert.

## Ansicht portieren

Verschieben Sie ein Expo-Router-Layout und -Bildschirm in Dateirouten, NavigationStack und Szene. Wenn Sie in der Nähe laufen, muss das alte Link-Öffnungsschema den aktuellen Host bedienen.

## Daten und Host

Verteilen Sie Berechtigungen und Build-Schlüssel in BuildProperties und Plattformmanifesten. Passen Sie Expo Modules API an einen getippten Vertrag und Systemhost an. Ersetzen Sie EAS-Aufgaben durch Ihre CI-Schritte.

## Beide Versionen vergleichen

Sammeln Sie signierte Testartefakte, überprüfen Sie das Upgrade mit vorhandenen Daten, Deep Link nach dem Kaltstart und das Berechtigungsverweigerungsszenario.

[Projektdokumentation](https://docs.expo.dev/versions/latest/)

## Bibliotheken und Werkzeuge

- [React Native Reanimated](/de/migrate/expo/reanimated/index.md)
- [FlashList](/de/migrate/expo/flashlist/index.md)
- [React Native Gestein Handler](/de/migrate/expo/gesture-handler/index.md)
- [Expo FileSystem](/de/migrate/expo/expo-file-system/index.md)
- [Expo SecureStore](/de/migrate/expo/expo-secure-store/index.md)
- [Expo Router](/de/migrate/expo/expo-router/index.md)
- [Expo-Meldungen](/de/migrate/expo/expo-notifications/index.md)
- [Expo Updates / EAS Update](/de/migrate/expo/expo-updates/index.md)
- [Expo Image](/de/migrate/expo/expo-image/index.md)
- [Expo-Kamera](/de/migrate/expo/expo-camera/index.md)
- [Expo Standort](/de/migrate/expo/expo-location/index.md)
- [Expo SQLite](/de/migrate/expo/expo-sqlite/index.md)
- [Expo TaskManager / BackgroundTask](/de/migrate/expo/expo-task-manager/index.md)
- [Expo AuthSessions](/de/migrate/expo/expo-auth-session/index.md)
- [Expo Print](/de/migrate/expo/expo-print/index.md)
- [EAS Build / Submit / Workflows](/de/migrate/expo/expo-build/index.md)
- [Expo Audio / Expo Video](/de/migrate/expo/expo-av/index.md)
