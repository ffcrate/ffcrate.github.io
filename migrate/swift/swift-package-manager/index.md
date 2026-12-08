# Swift Package Manager → FFCrate

Tool · Need an adapter

10,258 GitHub stars at 2026-12-04. [Source of indicator](https://github.com/swiftlang/swift-package-manager)

## API mapping

| In the original draft | In the FFCrate |
| --- | --- |
| `Package.swift, targets, products` | Cargo packages, features and profiles |
| `binaryTarget, resources, swift build` | ffcrate-pack and verifiable release |

## Port the feature

Separate Swift targets, resources and platform flags. Shared Rust modules are placed in Cargo workspace, Swift host is left by the owner of entitlements and builds of its Xcode targets.

### Targets, products and features

For each purpose, decide whether the native Swift host stays or moves to Rust. Move the scope of resources and the type of output artifact.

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

Check the target package, version and availability of resources.

### Artifacts and signature

CI should release a Cargo binary and, if necessary, a platform shell. Save the signature and version of the application in the output files.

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

Perform a clean installation from a new artifact.

[Example reference](/libraries/pack/)

## Verify the result

Check out the Xcode archive with the right architecture, characters, build number and resource paths.

## What FFCrate supports

Swift packets are connected in the project's host bandwidth. There are no external runtime dependencies in the FFCrate release graph.

[FFCrate documentation](/guides/project-structure/) · [Primary source](https://www.swift.org/package-manager/)
