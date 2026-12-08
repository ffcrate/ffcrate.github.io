# Expo Updates / EAS Update → FFCrate

Library · Partial coverage

7,826,952 npm · expo-updates downloads for 2026-11-26 – 2026-12-02. [Source of indicator](https://api.npmjs.org/downloads/point/2026-11-26:2026-12-02/expo-updates)

## API mapping

| In the original draft | In the FFCrate |
| --- | --- |
| `updates.url, runtimeVersion, channel` | signed package, index and compatibility |
| `EAS rollout, checkForUpdateAsync, reloadAsync` | release check and delivery channel |

## Port the feature

For macOS and Windows, publish the signed desktop package and its release index. Use the supported distribution channel for native mobile builds.

### Channels, versions and index

For each host, define a version of the package and a mirror. Separately store the data contract that is undergoing an update.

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

Submit an unavailable mirror and someone else's signature.

[Example reference](/libraries/ota/)

### Publication, installation and rollback

Separate the desktop package and the mobile release. Prepare a version, artifact, restore and check the circuit on rollback.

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

Returning to the previous release must open the previously created data.

## Verify the result

Install an older release. Leave one mirror offline, reject a package with a bad signature and verify that a failed install leaves the old app and data usable.

## What FFCrate supports

EAS Update selects an update compatible with a runtime version. FFCrate desktop OTA installs a signed package. Define your rollout policy around package versions.

[FFCrate documentation](/libraries/ota/) · [Primary source](https://docs.expo.dev/eas-update/introduction/)
