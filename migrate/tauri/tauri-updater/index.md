# Tauri Updater → FFCrate

Library · Partial coverage

1,521,216 downloads of npm · @tauri-apps/plugin-updater for 2026-11-26 – 2026-12-02. [Source of indicator](https://api.npmjs.org/downloads/point/2026-11-26:2026-12-02/@tauri-apps/plugin-updater)

## API mapping

| In the original draft | In the FFCrate |
| --- | --- |
| `pubkey, update endpoint, signature` | ffcrate-ota, mirrors and signed package |
| `check, downloadAndInstall` | release preparation, installation and restoration |

## Port the feature

Transfer the public key, release channels, version policy, and mirror availability to a signed FFCrate index. Use a separate first-switch chain from Tauri to a new package.

### Metadata, URL and verification

Form a new index and key for the selected channel, the version name and platform must match the available artifact.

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

Check for a choice between two mirrors and a bad signature.

[Example reference](/libraries/ota/)

### Installation, Progress and Fallback

Configure rollback policies and schema transitions separately from packet loading. Show an error if you can't apply the new version.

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

**Check your changes**

Stop in the middle of the download and check to open the old version.

## Verify the result

Perform normal upgrade, sign-up failure, network error, and rollback when restarting.

## What FFCrate supports

Manifestoes and signature schemes are different. Updating Linux requires an existing host.

[FFCrate documentation](/libraries/ota/) · [Primary source](https://v2.tauri.app/plugin/updater/)
