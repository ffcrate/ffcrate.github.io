# Actualizaciones OTA

Consulta los servidores espejo HTTPS e instala la versión compatible más reciente tras verificar la firma del paquete.

Plataformas — macOS · Windows .

El actualizador verifica el índice firmado, la compatibilidad y la huella del archivo. Publica el índice y el paquete en GitHub Releases, GitHub Pages u otro espejo HTTPS.

El actualizador de escritorio instala un paquete completo firmado para el sistema. Los formatos son PKG para macOS y MSIX para Windows.

## Inicio rápido

macOS o Windows · de la raíz del repositorio

```sh
cargo run --locked --offline -p ffcrate-gallery
```

En Updates, haga clic en Check for updates, luego Download and verify. El modo de prueba integrado verifica la firma en el fijo local.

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

### Configuración y verificación

- [`Config`](/api/rust/ffcrate/ota/struct.Config.html) App, canal, versión, espejos y teclas fijas.
- [`Updater::check`](/api/rust/ffcrate/ota/struct.Updater.html#method.check) - Revisa los índices y selecciona la versión.
- [`Check`](/api/rust/ffcrate/ota/struct.Check.html) Mirror resultados y una oferta compatible.
- [`Version`](/api/rust/ffcrate/ota/struct.Version.html) - Versión comparada de la versión.

### Paquete y instalación

- [`Offer::stage`](/api/rust/ffcrate/ota/struct.Offer.html#method.stage) Descarga el paquete y comprueba los metadatos firmados.
- [`stage_offline`](/api/rust/ffcrate/ota/fn.stage_offline.html) - Revisa el paquete instalador ya conectado.
- [`StagedUpdate`](/api/rust/ffcrate/ota/struct.StagedUpdate.html) Paquete comprobado antes de la instalación del sistema.
- [`InstallProgress`](/api/rust/ffcrate/ota/enum.InstallProgress.html) - Pasos de instalación que se pueden mostrar en UI.

## Limitaciones

- macOS establece el sistema PKG, Windows registra MSIX. la firma OTA y la firma del paquete de instalación nativo participan en diferentes verificaciones.
