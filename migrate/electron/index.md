# Electron → FFCrate

Trace renderer requests through preload and IPC before moving the first window.

## API mapping

| In the original draft | In the FFCrate |
| --- | --- |
| `BrowserWindow, nativeTheme, BrowserView` | WindowSpec, Stage and WebView |
| `main, renderer, preload, ipcMain.handle` | Typed Action and the WebView Boundary |
| React, Vue or DOM in renderer | `view!, Node, Scope` |
| `app.getPath, electron-store` | ffcrate-files, Store, schema check |
| `electron-builder, autoUpdater` | `ffcrate-pack, ffcrate-ota` |

## Port the feature

Move one screen to the same input data.

### BrowserWindow and application window

Emphasize windows, status, and your menu. Content that depends on Chromium, first leave it in an isolated WebView.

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

Open the second window and check the theme, sizes, and areas of focus.

[Example reference](/libraries/desktop/)

### IPC, preload and commands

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

**Check your changes**

Invoke the operation with 42 and 0. Check the resulting label and the error.

### Transfer of renderer components

Pick a guide to the original UI, move one route, save permissions and working main process handlers until the appropriate boundary is replaced.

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

Check the same screen on macOS/Windows with a keyboard and theme.

### Files, division of rights and settings

Copy the application data through a versioned format, transfer the user's secrets and settings with different adapters.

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

Check the launch without settings file, incompatible version and user migration.

### Package, installer and autoupdater

Collect the portable and installer, check the system signature and the path of user data. Auto-update after installation tests.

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

Perform a clean installation, then upgrade from the old release.

[Example reference](/libraries/pack/)

124,287 GitHub stars at 2026-12-04. [Source of indicator](https://github.com/electron/electron)

## Comparison with FFCrate

### Application host

#### `Electron`

Electron separates main, preload and renderer and supplies the Chromium environment.

[Project documentation](https://www.electronjs.org/docs/latest/tutorial/process-model)

#### FFCrate

The native FFCrate window draws a Rust tree by means of the host. Scene logic and platform commands can be linked directly or through a typed interface.

[FFCrate documentation](/libraries/desktop/)

### Delivery of desktop versions

#### `Electron`

Electron uses its packaging toolkit for artifacts and installers.

[Project documentation](https://www.electron.build/)

#### FFCrate

FFCrate assembles portable, online and offline variants from a single project: The packer and installation screen are built on its own SDK.

[FFCrate documentation](/libraries/pack/)

## Record the original behavior

Inventory main/preload/renderer, BrowserWindow, IPC, menu, push, and file rights. Secure the storage and existing update channel.

## Port the view

Replace BrowserWindow with a native FFCrate window, save file selection/system events from the outside. Move one route. Leave content with the DOM API in isolated WebView.

## Data and host

Select a strictly typed command boundary. Convert user storage under a copy of your profile. Signature and auto-update migrate in a separate release with a rollback.

## Compare both versions

Check the second instance, OS open-file, links, and restart, install, and save your user profile.

[Project documentation](https://www.electronjs.org/docs/latest/tutorial/process-model)

## Libraries and tools

- [Playwright](/migrate/electron/playwright/index.md)
- [electron-builder](/migrate/electron/electron-builder/index.md)
- [electron-store](/migrate/electron/electron-store/index.md)
- [electron-log](/migrate/electron/electron-log/index.md)
- [Tauri Updater](/migrate/electron/tauri-updater/index.md)
