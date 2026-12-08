# OTA updates

Check HTTPS mirrors and install the newest compatible release after verifying the package signature.

Platforms — macOS · Windows.

The updater checks the signed release index, package compatibility and file digest. Publish the index and package on GitHub Releases, GitHub Pages or another HTTPS mirror.

The desktop updater installs a full system-signed package. The built-in formats are PKG for macOS and MSIX for Windows.

## Quick start

macOS or Windows · from the root of the repository

```sh
cargo run --locked --offline -p ffcrate-gallery
```

In Updates, click Check for updates, then Download and verify. The built-in test mode checks the signature on the local fixture.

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

## Usage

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

### Configuration and verification

- [`Config`](/api/rust/ffcrate/ota/struct.Config.html) App, channel, version, mirrors and fixed keys.
- [`Updater::check`](/api/rust/ffcrate/ota/struct.Updater.html#method.check) - Checks the indexes and selects the version.
- [`Check`](/api/rust/ffcrate/ota/struct.Check.html) Mirror results and a compatible offer.
- [`Version`](/api/rust/ffcrate/ota/struct.Version.html) - Comparable version of the release.

### Package and installation

- [`Offer::stage`](/api/rust/ffcrate/ota/struct.Offer.html#method.stage) Downloads the package and checks the signed metadata.
- [`stage_offline`](/api/rust/ffcrate/ota/fn.stage_offline.html) - Checks the installed installer package already attached.
- [`StagedUpdate`](/api/rust/ffcrate/ota/struct.StagedUpdate.html) Checked package before system installation.
- [`InstallProgress`](/api/rust/ffcrate/ota/enum.InstallProgress.html) - Installation steps that can be shown in UI.

## Limitations

- macOS installs system PKG, Windows register MSIX. Signature OTA and signature of the native installation package are involved in different checks.
