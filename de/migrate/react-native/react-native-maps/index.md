# respond-native-maps → FFCrate

Bibliothek · Teilabdeckung

16.017 GitHub-Sterne bei 2026-12-04. [Indikatorquelle](https://github.com/react-native-maps/react-native-maps)

## API-Zuordnung

| Im Originalentwurf | Im FFCrate |
| --- | --- |
| `MapView, Region, Marker` | Kameramodell, ffcrate-maps, Marker-ID |
| `urlTile, providers, overlay` | Rasterquelle und Cache |

## Funktion portieren

Koordinaten, Kamerastatus und Marker markieren. Verwenden Sie für Kacheln ffcrate-maps und erhalten Sie Routen und Signaturen von Ihrem gewählten Anbieter über einen konsistenten API.

### Koordinaten, Region und Markierungen

Trennen Sie die Position des Geräts vom Bereich der Karte, konvertieren Sie die Koordinaten, halten Sie Breiten-, Längen- und Zentrierregeln ein.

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

**Änderungen überprüfen**

Überprüfen Sie separat auf verbotene Geolokalisierung und kein Netzwerk an einer bereits bekannten Position.

### Tails, Cache und Provider

Geben Sie den Schlüssel (Anbieter, z, x, y) und das Budget an: Wenn das ursprüngliche Szenario von Clustering, Route oder Vektoren abhängt, speichern Sie es auf der ISP-Seite zum Port.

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

**Änderungen überprüfen**

Vergleichen Sie Skala, Zuordnung und Verhalten in einem Antimeridian.

## Ergebnis prüfen

Überprüfen Sie die Zuordnung an der Grenze des Längengrads, Caching von Kacheln, Gesten, Geopositionsauflösung und Urheberschaft der Karte.

## Was FFCrate unterstützt

Es gibt eine Bitmap. Native MapKit/Google Maps-Objekte, Vektorstile, Routing und Clustering werden separat überprüft.

[FFCrate-Dokumentation](/de/api/#ffcrate-maps) · [Primärquelle](https://github.com/react-native-maps/react-native-maps)
