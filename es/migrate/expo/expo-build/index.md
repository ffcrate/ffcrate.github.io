# EAS Build / Submit / Workflows → FFCrate

Servicio · Cobertura parcial

## Correspondencia de API

| En el proyecto original | En la FFCrate |
| --- | --- |
| `eas.json, Build Profiles` | Perfil de carga, BuildProperties, firma del sistema |
| `EAS Submit, Workflows` | Equipos ffcrate-pack y CI |

## Porta la función

Transferir las variables y artefactos de cada perfil eas.json a CI. Recoger la liberación de Cargo, establecer los parámetros de host móvil en manifiestos y firmar con las plataformas.

### Perfiles y dependencias

Transfiera el perfil de construcción a conjuntos de plataformas/signación/features explícitos.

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

Compruebe el paquete con la plataforma y la versión elegidas.

### Paquetes de salida y CI

Recoger dev/release en pasos separados, firmar y enviar al canal de la plataforma. Compruebe en línea/offline/portable en una máquina limpia.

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

**Verifica los cambios**

Compare el tamaño y la composición de los artefactos y la instalación sin una red.

[Referencia del ejemplo](/es/libraries/pack/)

## Comprueba el resultado

Instala el artefacto en una máquina limpia, compruebe la segunda compilación en la parte superior del primero y compare el contenido offline/online/portable.

## Qué admite FFCrate

Las herramientas de empaquetado y en locales están disponibles. Servicio de granja de montaje, alimentación de stock y flujos de trabajo de liberación son personalizados por separado.

[Documentación de FFCrate](/es/libraries/pack/) · [Fuente primaria](https://docs.expo.dev/build/introduction/)
