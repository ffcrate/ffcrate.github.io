# EAS Build / Submit / Workflows → FFCrate

Service · Partial coverage

## API mapping

| In the original draft | In the FFCrate |
| --- | --- |
| `eas.json, Build Profiles` | Cargo profile, BuildProperties, system signature |
| `EAS Submit, Workflows` | ffcrate-pack and CI teams |

## Port the feature

Transfer the variables and artifacts of each eas.json profile to CI. Collect the release from Cargo, set the mobile host parameters in manifestos and sign with the platforms.

### Profiles and dependencies

Transfer the build profile to explicit platform/signing/features sets. Installation artifacts check separately for the host.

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

Check the package with the chosen platform and version.

### Output packages and CI

Collect dev/release in separate steps, sign and send to the platform channel. Check online/offline/portable on a clean machine.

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

Compare the size and composition of the artifacts and the installation without a network.

[Example reference](/libraries/pack/)

## Verify the result

Install the artifact on a clean machine, check the second build on top of the first and compare the contents offline/online/portable.

## What FFCrate supports

Packaging and on-premises tools are available. Assemblage farm service, stock feed and release workflows are customized separately.

[FFCrate documentation](/libraries/pack/) · [Primary source](https://docs.expo.dev/build/introduction/)
