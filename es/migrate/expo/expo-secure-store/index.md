# Expo SecureStore → FFCrate

Biblioteca · Cobertura parcial

12,116,240 npm · descargas de expo-secure-store para 2026-11-26 – 2026-12-02. [Fuente del indicador](https://api.npmjs.org/downloads/point/2026-11-26:2026-12-02/expo-secure-store)

## Correspondencia de API

| En el proyecto original | En la FFCrate |
| --- | --- |
| `setItemAsync, requireAuthentication` | ffcrate-secrets y autorización local |
| `keychainService, access groups, backup` | Reubicación dentro de una instalación de almacenamiento autorizada |

## Porta la función

Mueva los nombres lógicos y las limitaciones clave a ffcrate-secrets. Para las entradas más antiguas, organice una migración verificable en una versión que tenga el mismo acceso a Keychain o Keystore.

### Las claves y la política de acceso

Coincide el espacio de nombres, la clave y el host. Compruebe la disponibilidad de la cámara de seguridad del sistema y la reautorización de contratos.

`system_capability.rs`

```rust
use ffcrate::system::{Operation, Reply, Request, Status};

fn capabilities(action_id: u64) -> Request {
    Request::capabilities(action_id)
}

fn result(encoded: &str, operation: Operation) -> Result<bool, String> {
    let reply = Reply::decode(encoded).ok_or("Invalid host reply")?;
    if reply.status != Status::Ready {
        return Err(reply
            .message()
            .unwrap_or("Operation unavailable")
            .to_owned());
    }
    Ok(reply.supports(operation))
}
```

**Verifica los cambios**

Compruebe la bóveda inaccesible, cancelación de biometría y eliminación de llaves.

### Interruptor entre versiones de llavero / tienda de llaves

Exportar sólo la versión y el signo de estado. Mover los secretos a través de la API interna en la aplicación con el acceso correcto o solicitar reingreso.

`versioned_import.rs`

```rust
use std::collections::BTreeMap;

#[derive(Default, Debug, PartialEq, Eq)]
struct Preferences {
    compact: bool,
    limit: u32,
}

fn read_export(fields: &BTreeMap<String, String>) -> Result<Preferences, &'static str> {
    if fields.get("version").map(String::as_str) != Some("1") {
        return Err("unsupported export version");
    }
    Ok(Preferences {
        compact: fields
            .get("compact")
            .ok_or("missing compact")?
            .parse()
            .map_err(|_| "invalid compact flag")?,
        limit: fields
            .get("limit")
            .ok_or("missing limit")?
            .parse()
            .map_err(|_| "invalid page limit")?,
    })
}
```

**Verifica los cambios**

Compruebe la actualización con la sesión guardada y la negativa con una clave no disponible.

## Comprueba el resultado

Compruebe la reinstalación, actualización, cambio de biometría y no exportar secretos a almacenamiento convencional.

## Qué admite FFCrate

Los grupos de Keychain y los alias Android dependen de la identidad de la aplicación. El navegador no promete el mismo modelo de seguridad.

[Documentación de FFCrate](/es/api/#ffcrate-secrets) · [Fuente primaria](https://docs.expo.dev/versions/latest/sdk/securestore/)
