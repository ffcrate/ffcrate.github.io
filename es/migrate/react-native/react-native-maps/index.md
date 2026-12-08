# reaccion-native-maps → FFCrate

Biblioteca · Cobertura parcial

16,017 estrellas GitHub 2026-12-04. [Fuente del indicador](https://github.com/react-native-maps/react-native-maps)

## Correspondencia de API

| En el proyecto original | En la FFCrate |
| --- | --- |
| `MapView, Region, Marker` | Modelo de cámara, ffcrate-maps , ID de marcador |
| `urlTile, providers, overlay` | fuente de raster y caché |

## Porta la función

Coordenadas de alto nivel, estado de cámara y marcadores. Para fichas, utilice ffcrate-maps, y obtenga rutas y firmas de su proveedor elegido a través de un API consistente.

### Coordinaciones, región y marcadores

Separa la ubicación del dispositivo desde la zona del mapa. Convierta las coordenadas, manteniendo reglas de latitud, longitud y centro.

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

Comprobar separadamente la geolocalización prohibida y ninguna red en una posición ya conocida.

### Tails, caché y proveedor

Especifique la clave (provider, z, x, y) y el presupuesto. Si el escenario inicial depende de agrupación, ruta o vectores, guarde en el lado ISP al puerto.

`memory_cache.rs`

```rust
#[cfg(feature = "cache")]
use ffcrate::cache::{Limits, MemoryCache};

#[cfg(feature = "cache")]
fn thumbnail(
    cache: &mut MemoryCache<Vec<u8>>,
    key: &str,
    load: impl FnOnce() -> Vec<u8>,
) -> Vec<u8> {
    if let Some(bytes) = cache.get(key) {
        return bytes.clone();
    }
    let bytes = load();
    let _ = cache.insert(key.to_owned(), bytes.clone(), bytes.len() as u64);
    bytes
}

#[cfg(feature = "cache")]
fn thumbnails() -> MemoryCache<Vec<u8>> {
    MemoryCache::new(Limits {
        max_total_bytes: Some(32 * 1024 * 1024),
        ..Limits::default()
    })
}
```

**Verifica los cambios**

Compare escala, atribución y comportamiento en un antimeridio.

## Comprueba el resultado

Compruebe la asignación en el límite de longitud, caché de fichas, gestos, resolución de geoposición y autoría del mapa.

## Qué admite FFCrate

Hay un bitmap. Native MapKit/Google Maps objetos, estilos vectoriales, enrutamiento y agrupación se verifican por separado.

[Documentación de FFCrate](/es/api/#ffcrate-maps) · [Fuente primaria](https://github.com/react-native-maps/react-native-maps)
