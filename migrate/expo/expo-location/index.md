# Expo Location → FFCrate

Library · Partial coverage

4,307,222 npm · expo-location downloads for 2026-11-26 – 2026-12-02. [Source of indicator](https://api.npmjs.org/downloads/point/2026-11-26:2026-12-02/expo-location)

## API mapping

| In the original draft | In the FFCrate |
| --- | --- |
| `requestForegroundPermissionsAsync, getCurrentPositionAsync` | LocationOptions and Host Rights |
| `watchPositionAsync, startLocationUpdatesAsync` | `LocationOptions::watch, stop_location` |

## Port the feature

Separate getCurrentPosition, foreground watch, permissions, background location and geocoding. Use the ffcrate-system for foreground photography and observation, leave the rest to the native adapter.

### Permissions and one dimension

Specify permission before calling locate. Distinguish the user's refusal from an unavailable service.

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

**Check your changes**

Check the precise and limited geo-location.

### Observation and background

Tie the watcher to the screen time.Background mode explicitly plan through the supported native mechanism and its resolutions.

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

Walk away from the screen and make sure the foreground watcher is complete.

## Verify the result

Revoke permission, check approximate coordinates and accuracy, restore after a cold start and stop subscriptions.

## What FFCrate supports

Background geolocation, geofencing and geocoding require a separate module.

[FFCrate documentation](/api/#ffcrate-system) · [Primary source](https://docs.expo.dev/versions/latest/sdk/location/)
