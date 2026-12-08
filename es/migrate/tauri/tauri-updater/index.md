# Actualizador de Tauri → FFCrate

Biblioteca · Cobertura parcial

1.521.216 descargas de npm · @tauri-apps/plugin-updater para 2026-11-26 – 2026-12-02. [Fuente del indicador](https://api.npmjs.org/downloads/point/2026-11-26:2026-12-02/@tauri-apps/plugin-updater)

## Correspondencia de API

| En el proyecto original | En la FFCrate |
| --- | --- |
| `pubkey, update endpoint, signature` | ffcrate-ota , espejos y paquete firmado |
| `check, downloadAndInstall` | preparación de la liberación, instalación y restauración |

## Porta la función

Transfiera la clave pública, canales de liberación, la política de versión y la disponibilidad de espejo a un índice FFCrate firmado. Utilice una cadena de primer plano independiente de Tauri a un nuevo paquete.

### Metadatos, URL y verificación

Forma un nuevo índice y clave para el canal seleccionado, el nombre de la versión y la plataforma deben coincidir con el artefacto disponible.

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

**Verifica los cambios**

Compruebe una opción entre dos espejos y una mala firma.

[Referencia del ejemplo](/es/libraries/ota/)

### Instalación, progreso y retroceso

Configure las políticas de devolución de rollos y las transiciones de esquemas por separado de la carga de paquetes. Muestra un error si no puedes aplicar la nueva versión.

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

**Verifica los cambios**

Parar en medio de la descarga y comprobar para abrir la versión antigua.

## Comprueba el resultado

Realizar actualización normal, fallo de registro, error de red y retroceso al reiniciar.

## Qué admite FFCrate

Manifiestos y esquemas de firma son diferentes. Actualizar Linux requiere un host existente.

[Documentación de FFCrate](/es/libraries/ota/) · [Fuente primaria](https://v2.tauri.app/plugin/updater/)
