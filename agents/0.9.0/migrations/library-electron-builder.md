# electron-builder → FFCrate

Tool · Partial coating

14,733 GitHub stars at 2026-12-04. [Source of indicator](https://github.com/electron-userland/electron-builder)

## API mapping

| In the original draft | In the FFCrate |
| --- | --- |
| `electron-builder targets, nsis, dmg` | `ffcrate-pack, online/offline/portable` |
| `appId, publish, signing` | Bundle ID, signed package, OTA |

## Port the feature

Match appId, signing identity, protocols, resources, installer hooks, and auto-update. Collect with your portable/online/offline packager and your signature system.

### Installer and portable

Compar the architectures, leave the user a clear installation method. Collect the platform signature components outside the UI.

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

Check the files offline and run on a clean machine.

[Example reference](/libraries/pack/)

### Signature, application ID and updates

Save the identity of the update or provide for data transition. Check matching version/platform on the artifact.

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

Install the previous build and update it with the same ID.

## Verify the result

Check the store/desktop package where it is supported, first install, update, and remove.

## What FFCrate supports

Electron target recipes, Linux and install hooks are not imported.

[FFCrate documentation](/libraries/pack/) · [Primary source](https://www.electron.build/)
