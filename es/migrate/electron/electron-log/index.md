# electron-log → FFCrate

Biblioteca · Cobertura parcial

1,478 estrellas GitHub 2026-12-04. [Fuente del indicador](https://github.com/megahertz/electron-log)

## Correspondencia de API

| En el proyecto original | En la FFCrate |
| --- | --- |
| `log.transports.file, log.level` | ID de la revista local y de la Asamblea |
| `main/renderer logs, scope` | Diagnóstico de acogida y exportación de tipo |

## Porta la función

Escriba contextos de renderizado/principal, niveles de archivo y rotación. Mueva eventos de ciclo de vida a Diario y deje un comando de diagnóstico legible por el usuario.

### Registros, niveles y versión

Reducir categorías y campos a eventos estructurados. Montar el campo explícito para vincular la revista con los personajes.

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

Compare la nueva versión de grabación, reinicio y artefacto.

### Colección y exportación del informe

Almacene la ventana y las etiquetas de proceso en un registro, envíe la descarga a un comando explícito después de que los campos hayan sido filtrados.

`host_command.rs`

```rust
enum Command {
    OpenOrder(u64),
    Cancel,
}

fn decode(name: &str, payload: &str) -> Option<Command> {
    match name {
        "open-order" => Some(Command::OpenOrder(payload.parse().ok()?)),
        "cancel" if payload.is_empty() => Some(Command::Cancel),
        _ => None,
    }
}
```

**Verifica los cambios**

Compruebe el informe local desde dos ventanas y ocultar campos sensibles.

## Comprueba el resultado

Compruebe la preservación de los últimos acontecimientos después del accidente y la ausencia de secretos en los campos exportados.

## Qué admite FFCrate

Los contextos de registro de aplicaciones y servidor de agregación siguen siendo parte de la aplicación.

[Documentación de FFCrate](/es/api/#ffcrate-diagnostics) · [Fuente primaria](https://github.com/megahertz/electron-log)
