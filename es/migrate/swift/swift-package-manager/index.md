# Swift Package Manager → FFCrate

Herramienta · Necesita un adaptador

10,258 estrellas GitHub 2026-12-04. [Fuente del indicador](https://github.com/swiftlang/swift-package-manager)

## Correspondencia de API

| En el proyecto original | En la FFCrate |
| --- | --- |
| `Package.swift, targets, products` | Paquetes de carga, características y perfiles |
| `binaryTarget, resources, swift build` | ffcrate-pack y liberación verificable |

## Porta la función

Los módulos compartidos Rust se colocan en el espacio de trabajo de Cargo, el host Swift es dejado por el propietario de los derechos y la construcción de sus objetivos Xcode.

### Metas, productos y características

Para cada propósito, decida si el host Swift nativo se queda o se mueve a Rust. Mueva el alcance de los recursos y el tipo de artefacto de salida.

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

Compruebe el paquete de destino, la versión y la disponibilidad de recursos.

### Artículos y firma

El CI debe lanzar un Cargo binario y, si es necesario, una concha de plataforma. Guardar la firma y la versión de la aplicación en los archivos de salida.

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

Realizar una instalación limpia desde un nuevo artefacto.

[Referencia del ejemplo](/es/libraries/pack/)

## Comprueba el resultado

Echa un vistazo al archivo Xcode con la arquitectura correcta, caracteres, construir número y rutas de recursos.

## Qué admite FFCrate

Los paquetes giratorios están conectados en el ancho de banda anfitriona del proyecto. No hay dependencias externas de tiempo de ejecución en el gráfico de liberación FFCrate.

[Documentación de FFCrate](/es/guides/project-structure/) · [Fuente primaria](https://www.swift.org/package-manager/)
