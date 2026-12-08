# Expo → FFCrate

Keep the route names and review each Expo module for a corresponding host capability and permission.

## Migration examples

- [Choose and preview a photo](/migrate/expo/pick-photo/index.md)

## API mapping

| In the original draft | In the FFCrate |
| --- | --- |
| `app/[id].tsx, Stack, useLocalSearchParams` | `file_routes!, LayoutMatch, NavigationStack` |
| `View, Text` | `View, Node, Scope` |
| `app.json, plugins, usePermissions` | `BuildProperties, Request::capabilities, PermissionStatus` |
| `CameraView, onBarcodeScanned` | `Camera::open, scan, close` |
| `expo-file-system, expo-sqlite, SecureStore` | `ffcrate-files, ffcrate-db, ffcrate-secrets` |
| `TaskManager, BackgroundTask` | `Worklet, native scheduler` |
| `eas.json build profile, EAS Submit` | `Cargo, BuildProperties, ffcrate-pack` |
| `EAS Update, runtimeVersion` | `ffcrate-ota, signed package` |

## Port the feature

Move one screen to the same input data.

### File routes, parameters and layouts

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

**Check your changes**

Open /orders/42 and an invalid ID. Verify Order 42 and Order not found respectively.

### Moving one screen

Port the React Native views and the screen's state. Keep its entry route during the migration so you can switch over one screen at a time.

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

**Check your changes**

Compare text, buttons and available actions on Android, iOS and the web.

### Permissions and native configuration

List the manifest entries, entitlements and property-list keys each config plugin adds. Validate them in the native build. Drive the UI with the permission status returned at runtime.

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

**Check your changes**

Test a clean install, denial and an operation unsupported by the host. Check the UI after retrying the permission request.

### Camera preview and barcode scanning

Let the screen own the camera session and keep its preview key stable. Handle scan results as screen actions and close the session when leaving.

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

**Check your changes**

Scan a QR code. Leave the screen before a second scan completes and verify that the camera is released.

### Files, SQLite and secure storage

Plan separate moves for user files, SQLite records and secrets. Check schema versions and test data import before switching the app to the new storage.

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

**Check your changes**

Import a copy of the previous release's data twice. Compare record IDs and confirm that the second import leaves no duplicates.

### Background work and app suspension

Use a `Worklet` for work inside a running app. For execution after suspension, use a supported system scheduler or transfer API and persist the job state.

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

**Check your changes**

Cancel a task while the app is active. On each supported OS, background the app and check whether the system-owned operation resumes.

[Example reference](/libraries/hooks/#api)

### Build profiles and installers

Map each profile to a platform, signing identity and package contents. Build with Cargo and run desktop packaging or store submission as separate release steps.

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

**Check your changes**

Install the offline package with networking disabled. Start it and check the version against the release you selected.

[Example reference](/libraries/pack/)

### Update channels and package signing

Publish signed packages for macOS and Windows and point the app to the mirrors for its channel. Ship mobile executable code through the platform's distribution channel.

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

**Check your changes**

Take one mirror offline, try a package with a bad signature and interrupt an installation. Verify the app can still start.

[Example reference](/libraries/ota/)

53,983 GitHub stars at 2026-12-04. [Source of indicator](https://github.com/expo/expo)

## Comparison with FFCrate

### Routes

#### `Expo`

Expo Router builds pages and navigation from files, supports deep links and a shared route for mobile and web hosts.

[Project documentation](https://docs.expo.dev/router/introduction/)

#### FFCrate

FFCrate links the file route to Rust types and stores the state in a screen instance. One route can be opened in Storybook for different hosts.

[FFCrate documentation](/libraries/routing/)

### Delivery of desktop

#### `Expo`

EAS Build creates application binaries. EAS Update distributes JavaScript and assets to builds with a compatible runtime version.

[Project documentation](https://docs.expo.dev/eas-update/introduction/)

#### FFCrate

On macOS and Windows, FFCrate OTA downloads and verifies the whole signed desktop package. Choose portable, online or offline packaging for distribution.

[FFCrate documentation](/libraries/ota/)

### OS modules

#### `Expo`

Expo modules provide JavaScript APIs for devices, resolutions, and media.

[Project documentation](https://docs.expo.dev/versions/latest/)

#### FFCrate

FFCrate provides Rust-methods and typed responses of native hosts. BuildProperties checks the entries in manifests, and the Web target can select the available browser capabilities.

[FFCrate documentation](/api/#ffcrate-build-properties)

## Record the original behavior

Take a list of expo* modules, app.config, config plugins, associated domains, and EAS profiles. Separately write down what really works only in development build.

## Port the view

Move one Expo Router layout and screen to file routes, NavigationStack, and Scene. When running nearby, the old link-opening scheme must serve the current host.

## Data and host

Distribute permissions and build keys in BuildProperties and platform manifests. Match Expo Modules API to a typed contract and system host. Replace EAS tasks with your CI steps.

## Compare both versions

Collect signed test artifacts, check upgrade with existing data, deep link after cold start, and permission denial scenario.

[Project documentation](https://docs.expo.dev/versions/latest/)

## Libraries and tools

- [React Native Reanimated](/migrate/expo/reanimated/index.md)
- [FlashList](/migrate/expo/flashlist/index.md)
- [React Native Gesture Handler](/migrate/expo/gesture-handler/index.md)
- [Expo FileSystem](/migrate/expo/expo-file-system/index.md)
- [Expo SecureStore](/migrate/expo/expo-secure-store/index.md)
- [Expo Router](/migrate/expo/expo-router/index.md)
- [Expo Notifications](/migrate/expo/expo-notifications/index.md)
- [Expo Updates / EAS Update](/migrate/expo/expo-updates/index.md)
- [Expo Image](/migrate/expo/expo-image/index.md)
- [Expo Camera](/migrate/expo/expo-camera/index.md)
- [Expo Location](/migrate/expo/expo-location/index.md)
- [Expo SQLite](/migrate/expo/expo-sqlite/index.md)
- [Expo TaskManager / BackgroundTask](/migrate/expo/expo-task-manager/index.md)
- [Expo AuthSession](/migrate/expo/expo-auth-session/index.md)
- [Expo Print](/migrate/expo/expo-print/index.md)
- [EAS Build / Submit / Workflows](/migrate/expo/expo-build/index.md)
- [Expo Audio / Expo Video](/migrate/expo/expo-av/index.md)
