# electron-builder → FFCrate

Herramienta · Recubrimiento parcial

14,733 estrellas GitHub 2026-12-04. [Fuente del indicador](https://github.com/electron-userland/electron-builder)

## Correspondencia de API

| En el proyecto original | En la FFCrate |
| --- | --- |
| `electron-builder targets, nsis, dmg` | `ffcrate-pack, online/offline/portable` |
| `appId, publish, signing` | Identificación del paquete, paquete firmado, OTA |

## Porta la función

Coincide con appId, identidad de firma, protocolos, recursos, ganchos de instalación y auto-actualización. Recoge con tu paquete portátil/online/offline y tu sistema de firma.

### Instalador y portátil

Cubra las arquitecturas, deje al usuario un método de instalación claro. Recoge los componentes de la firma de la plataforma fuera de la interfaz de usuario.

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

Compruebe los archivos fuera de línea y ejecutar en una máquina limpia.

[Referencia del ejemplo](/es/libraries/pack/)

### Firma, ID de aplicación y actualizaciones

Guardar la identidad de la actualización o proporcionar para la transición de datos. Chequear la versión de coincidencia/platform en el artefacto.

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

Instala la compilación anterior y actualízala con el mismo ID.

## Comprueba el resultado

Revise el paquete de tienda/desktop donde está soportado, primero instalar, actualizar y eliminar.

## Qué admite FFCrate

Las recetas de electrones, Linux e instalar ganchos no son importados.

[Documentación de FFCrate](/es/libraries/pack/) · [Fuente primaria](https://www.electron.build/)
