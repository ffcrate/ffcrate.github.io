# Expo Location → FFCrate

Bibliothek · Teilabdeckung

4.307.222 npm · Downloads der Expo-Location für 2026-11-26 – 2026-12-02. [Indikatorquelle](https://api.npmjs.org/downloads/point/2026-11-26:2026-12-02/expo-location)

## API-Zuordnung

| Im Originalentwurf | Im FFCrate |
| --- | --- |
| `requestForegroundPermissionsAsync, getCurrentPositionAsync` | LocationOptions und Host-Rechte |
| `watchPositionAsync, startLocationUpdatesAsync` | `LocationOptions::watch, stop_location` |

## Funktion portieren

Separate getCurrentPosition, Vordergrunduhr, Berechtigungen, Hintergrundortung und Geocodierung. Verwenden Sie den ffcrate-system für Vordergrundfotografie und -beobachtung, überlassen Sie den Rest dem nativen Adapter.

### Berechtigungen und eine Dimension

Berechtigung angeben, bevor Sie local anrufen: Unterscheiden Sie die Ablehnung des Benutzers von einem nicht verfügbaren Dienst.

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

**Änderungen überprüfen**

Überprüfen Sie den genauen und begrenzten Geo-Standort.

### Beobachtung und Hintergrund

Binden Sie den Beobachter an den Bildschirm time.Background-Modus, um den unterstützten nativen Mechanismus und seine Auflösungen explizit zu planen.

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

Gehen Sie vom Bildschirm weg und stellen Sie sicher, dass der Vordergrundbeobachter vollständig ist.

## Ergebnis prüfen

Entziehen Sie die Berechtigung, überprüfen Sie die ungefähren Koordinaten und die Genauigkeit, stellen Sie nach einem Kaltstart wieder her und beenden Sie Abonnements.

## Was FFCrate unterstützt

Hintergrundgeolokalisierung, Geofencing und Geocoding erfordern ein separates Modul.

[FFCrate-Dokumentation](/de/api/#ffcrate-system) · [Primärquelle](https://docs.expo.dev/versions/latest/sdk/location/)
