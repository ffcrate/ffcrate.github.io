# Empaquetador

Empaqueta la aplicación como archivo portátil, instalador en línea pequeño o instalador sin conexión completo.

Plataformas — macOS · Windows .

El archivo portátil contiene la aplicación y sus recursos. El instalador en línea descarga el paquete firmado y el instalador sin conexión lo incluye.

La interfaz de instalación muestra el origen elegido, la descarga, la verificación y la instalación. Añade el texto de licencia si el paquete lo requiere.

## Inicio rápido

De la raíz del repositorio

```sh
cargo run --locked --offline -p ffcrate-pack --bin ffcrate-pack -- --help
```

El informe muestra los objetivos de la colección, los formatos de entrega y las configuraciones de firma. El ejemplo a continuación recoge portátil sin red.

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

### Formatos

- [`Delivery`](/api/rust/ffcrate_pack/enum.Delivery.html) Descarga en línea el paquete preparado, sin conexión lo contiene dentro.
- [`Manifest`](/api/rust/ffcrate_pack/struct.Manifest.html) Configuración del instalador, espejos y firmas.
- [`Manifest::decode`](/api/rust/ffcrate_pack/struct.Manifest.html#method.decode) - Desmonta la configuración del contenido del paquete.

### Preparación de la instalación

- [`read_license`](/api/rust/ffcrate_pack/fn.read_license.html) - Lee el texto opcional de la licencia.
- [`stage_offline`](/api/rust/ffcrate/ota/fn.stage_offline.html) Comproba el paquete incorporado antes de la instalación.

## Limitaciones

- La firma de paquetes nativos utiliza las herramientas macOS o Windows. Portable se recoge sin colocar el índice en el servidor.
