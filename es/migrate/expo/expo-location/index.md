# Expo Location → FFCrate

Biblioteca · Cobertura parcial

4,307,222 npm · descargas de ubicación de expo para 2026-11-26 – 2026-12-02. [Fuente del indicador](https://api.npmjs.org/downloads/point/2026-11-26:2026-12-02/expo-location)

## Correspondencia de API

| En el proyecto original | En la FFCrate |
| --- | --- |
| `requestForegroundPermissionsAsync, getCurrentPositionAsync` | UbicaciónOpciones y Derechos de Host |
| `watchPositionAsync, startLocationUpdatesAsync` | `LocationOptions::watch, stop_location` |

## Porta la función

Separar getCurrentPosition, reloj de primer plano, permisos, ubicación de fondo y geocodificación. Utilice el ffcrate-system para la fotografía y observación del primer plano, dejar el resto al adaptador nativo.

### Permisos y una dimensión

Especifique el permiso antes de llamar a Localizar. Destinguir la negativa del usuario de un servicio no disponible.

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

Compruebe la geolocalización precisa y limitada.

### Observaciones y antecedentes

Tie the watcher to the screen time.Modo de inicio plan explícitamente a través del mecanismo nativo soportado y sus resoluciones.

`location.rs`

```rust
use ffcrate::system::{Location, LocationOptions, Reply, Request, stop_location};

fn start_tracking() -> Request {
    LocationOptions::default().watch(51, 2_000)
}

fn coordinates(reply: &Reply) -> Option<(f64, f64)> {
    let location = Location::from_reply(reply)?;
    Some((location.latitude, location.longitude))
}

fn stop_tracking() -> Request {
    stop_location(52)
}
```

**Verifica los cambios**

Camina lejos de la pantalla y asegúrate de que el reloj de primer plano esté completo.

## Comprueba el resultado

Rechazar permiso, comprobar coordenadas aproximadas y precisión, restaurar después de un inicio frío y parar las suscripciones.

## Qué admite FFCrate

La geolocalización de fondo, geosentencia y geocodificación requieren un módulo separado.

[Documentación de FFCrate](/es/api/#ffcrate-system) · [Fuente primaria](https://docs.expo.dev/versions/latest/sdk/location/)
