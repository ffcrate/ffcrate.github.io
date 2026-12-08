# Sentry → FFCrate

Biblioteca · Cobertura parcial

1,828 GitHub · Sentry for React Native stars at 2026-12-04. [Fuente del indicador](https://github.com/getsentry/sentry-react-native)

## Correspondencia de API

| En el proyecto original | En la FFCrate |
| --- | --- |
| `breadcrumbs, release, environment` | Journal, assemblies metadata and export boundary |
| `captureException, beforeSend, symbolication` | Local reporte, filtro y frontera de exportación |

## Porta la función

Transfiera la miga de pan y construya el ID a su Diario local, habilitar la tarifa para los eventos de plataforma deseados. Exportar y simbolismo servidor se conectan en el límite del producto.

### Eventos, revista y versión

Definir el diagrama de eventos locales y el método de simbolización según la versión, dejar la agregación y notificaciones en integración con el servicio seleccionado.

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

Asegúrese de que el registro de la nueva versión se ajuste a la construcción deseada.

### Errores, privacidad y descarga

Guardar el tipo de evento, estado y enlace de construcción disponible. Filtrar valores antes de grabar y enviar bajo un contrato explícito.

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

Crear un fallo de prueba, recoger el informe después del reinicio, y comparar los campos de camuflaje.

## Comprueba el resultado

Grabar la caída en el proceso de prueba, comprobar la recuperación del registro y coincidir los símbolos de la versión de construcción.

## Qué admite FFCrate

FFCrate tiene diagnósticos locales, y la agregación, simbolización y localización entre los servicios siguen siendo el contorno externo.

[Documentación de FFCrate](/es/api/#ffcrate-diagnostics) · [Fuente primaria](https://docs.sentry.io/platforms/react-native/)
