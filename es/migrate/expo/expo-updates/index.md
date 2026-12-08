# Actualizaciones de Expo / Actualización de EAS → FFCrate

Biblioteca · Cobertura parcial

7,826,952 npm · descargas actualizadas para 2026-11-26 – 2026-12-02. [Fuente del indicador](https://api.npmjs.org/downloads/point/2026-11-26:2026-12-02/expo-updates)

## Correspondencia de API

| En el proyecto original | En la FFCrate |
| --- | --- |
| `updates.url, runtimeVersion, channel` | paquete firmado, índice y compatibilidad |
| `EAS rollout, checkForUpdateAsync, reloadAsync` | canal de registro de salida y entrega |

## Porta la función

Publica en macOS y Windows el paquete de escritorio firmado y su índice. Usa el canal de distribución compatible para compilaciones móviles nativas.

### Canales, versiones e índice

Para cada host, defina una versión del paquete y un espejo. Almacene separadamente el contrato de datos que está siendo objeto de una actualización.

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

Presentar un espejo no disponible y la firma de alguien más.

[Referencia del ejemplo](/es/libraries/ota/)

### Publicación, instalación y retroceso

Separa el paquete de escritorio y la versión móvil. Preparar una versión, artefacto, restaurar y comprobar el circuito en rolloback.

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

Volver a la versión anterior debe abrir los datos previamente creados.

## Comprueba el resultado

Instala una versión anterior. Desconecta un espejo, comprueba el rechazo de una firma inválida y verifica que tras un fallo de instalación quedan utilizables la aplicación anterior y sus datos.

## Qué admite FFCrate

EAS Update selecciona una actualización compatible con la versión del entorno de ejecución. El OTA de escritorio de FFCrate instala un paquete firmado. Define el despliegue según la versión del paquete.

[Documentación de FFCrate](/es/libraries/ota/) · [Fuente primaria](https://docs.expo.dev/eas-update/introduction/)
