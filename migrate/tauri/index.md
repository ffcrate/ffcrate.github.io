# Tauri → FFCrate

Choose which WebView content to retain and map the commands that cross into the Rust host.

## API mapping

| In the original draft | In the FFCrate |
| --- | --- |
| `Tauri WebView, React/Vue frontend` | Scene and WindowSpec, ffcrate-webview |
| `invoke, #[tauri::command], managed State` | Action, Services, Verified Messages |
| `Tauri plugin, permissions` | System Packages and Request/Reply |
| `Tauri Store, appDataDir` | Store, ffcrate-files, versioned imports |
| `tauri build, updater, plugin store` | ffcrate-pack signed by the OTA index |

## Port the feature

Move one screen to the same input data.

### WebView, Window and UI

Select scripts that can be expressed as shared nodes. For HTML surfaces with important browser APIs, select WebView.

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

**Check your changes**

Check out the regular windows, availability, and separate built-in page.

[Example reference](/libraries/desktop/)

### Teams, state and capabilities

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

**Check your changes**

Supply 42 and 0 to both operations. Check the returned text and the validation error.

### Plugins and native queries

Mark the operation, hosts supported, and permissions required. Select a script replacement, including dialog cancellation.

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

Check for unavailable capability and returns after system action.

### Store, settings and user data

Remove the export of keys, leave the desired values in the old storage before checking. Version the new format.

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

**Check your changes**

Check the unknown version, re-import and value with Unicode.

### Packaging and signing of updates

Separate the application ID, the signature keys, and the regular release, and save a regular recovery path for the damaged artifact.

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

Check two mirrors, incorrect signature and rollback.

[Example reference](/libraries/ota/)

113,498 GitHub stars at 2026-12-04. [Source of indicator](https://github.com/tauri-apps/tauri)

## Comparison with FFCrate

### Window and boundary UI

#### `Tauri`

Tauri connects the web interface in the WebView system with Rust commands.

[Project documentation](https://v2.tauri.app/concept/architecture/)

#### FFCrate

Describe the FFCrate interface and domain model with common Rust types for native Canvas. The built-in WebView is available for isolated web screens.

[FFCrate documentation](/libraries/desktop/)

### Updating the annex

#### `Tauri`

Tauri updater verifies the signature of the artifact and uses platform packages.

[Project documentation](https://v2.tauri.app/plugin/updater/)

#### FFCrate

FFCrate checks the signed index and package, can choose the newest version from several mirrors. GitHub Releases or Pages are suitable as a file distribution.

[FFCrate documentation](/libraries/ota/)

## Record the original behavior

List invoke, capabilities, windows, plugin commands, file protocol, and IPC. Define what you need from Linux, desktop, and mobile host.

## Port the view

Select the native FFCrate window or web route. Embed the HTML-dependent portion as WebView with explicit RPC. Transfer the remaining windows to Application and WindowCommand.

## Data and host

Reuse Rust commands through services and reduce the IPC edge. Limit the rights at the API level, save the user folders, formats and signature of the package.

## Compare both versions

For each window, check drag/drop, closing, deep links, RPC version mismatch, and WebView security model.

[Project documentation](https://v2.tauri.app/concept/architecture/)

## Libraries and tools

- [Tauri commands / WebView](/migrate/tauri/tauri/index.md)
- [Playwright](/migrate/tauri/playwright/index.md)
- [Tauri Dialog](/migrate/tauri/tauri-dialog/index.md)
- [Tauri Updater](/migrate/tauri/tauri-updater/index.md)
- [Tauri Shell / sidecars](/migrate/tauri/tauri-plugin-shell/index.md)
- [Tauri Store](/migrate/tauri/tauri-store/index.md)
