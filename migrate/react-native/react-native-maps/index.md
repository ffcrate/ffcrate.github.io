# react-native-maps → FFCrate

Library · Partial coverage

16,017 GitHub stars at 2026-12-04. [Source of indicator](https://github.com/react-native-maps/react-native-maps)

## API mapping

| In the original draft | In the FFCrate |
| --- | --- |
| `MapView, Region, Marker` | Camera model, ffcrate-maps, marker ID |
| `urlTile, providers, overlay` | raster source and cache |

## Port the feature

Highlight coordinates, camera status, and markers. For tiles, use ffcrate-maps, and get routes and signatures from your chosen provider through a consistent API.

### Coordinates, region and markers

Separate the location of the device from the area of the map. Convert the coordinates, maintaining latitude, longitude and centering rules.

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

**Check your changes**

Separately check for prohibited geolocation and no network at an already known position.

### Tails, cache and provider

Specify the key (provider, z, x, y) and budget. If the initial scenario depends on clustering, route, or vectors, save it on the ISP side to the port.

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

**Check your changes**

Compare scale, attribution, and behavior in an antimeridian.

## Verify the result

Check the mapping at the boundary of longitude, caching of tiles, gestures, geoposition resolution and authorship of the map.

## What FFCrate supports

There's a bitmap. Native MapKit/Google Maps objects, vector styles, routing and clustering are checked separately.

[FFCrate documentation](/api/#ffcrate-maps) · [Primary source](https://github.com/react-native-maps/react-native-maps)
