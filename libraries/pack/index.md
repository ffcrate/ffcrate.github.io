# Packager

Package an app as a portable archive, a small online installer or a complete offline installer.

Platforms — macOS · Windows.

The portable archive includes the app and its resources. The online installer downloads the signed package. The offline installer includes that package.

The setup UI displays the selected source, download, verification and installation. Add license text when the package requires it.

## Quick start

From the root of the repository

```sh
cargo run --locked --offline -p ffcrate-pack --bin ffcrate-pack -- --help
```

The report shows the assembly targets, delivery formats and signature parameters. The example below collects portable without network.

## JSX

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

## Usage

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
            <Button key={change} action={change} label={name}/>
            <Text text={files} wrap={true} color_role={ColorRole::Secondary}/>
        </Column>
    }
}
```

## Rust API

### Forms

- [`Delivery`](/api/rust/ffcrate_pack/enum.Delivery.html) Online downloads the prepared package, offline contains it inside.
- [`Manifest`](/api/rust/ffcrate_pack/struct.Manifest.html) Configuration of installer, mirrors and signatures.
- [`Manifest::decode`](/api/rust/ffcrate_pack/struct.Manifest.html#method.decode) - Disassembles the configuration from the contents of the package.

### Preparation of installation

- [`read_license`](/api/rust/ffcrate_pack/fn.read_license.html) - Reads the optional text of the license.
- [`stage_offline`](/api/rust/ffcrate/ota/fn.stage_offline.html) Checks the built-in package before installation.

## Limitations

- Signature of native packages uses tools macOS or Windows. Portable is collected without placing the index on the server.
