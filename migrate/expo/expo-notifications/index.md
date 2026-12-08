# Expo Notifications → FFCrate

Library · Partial coverage

10,185,132 npm · expo-notifications downloads for 2026-11-26 – 2026-12-02. [Source of indicator](https://api.npmjs.org/downloads/point/2026-11-26:2026-12-02/expo-notifications)

## API mapping

| In the original draft | In the FFCrate |
| --- | --- |
| `requestPermissionsAsync, Android channels` | ffcrate-notifications, host permissions |
| `notification response, data.url` | Deeplinks and Verified Messages |

## Port the feature

Match local notifications, subscriptions, action categories, and routes from payload. For remote delivery, select each host’s conductor and update the tokens on the server.

### Permits and channels

Link the channel, permission, and opt-out processing to a specific OS. Check the manifesto's platform entries.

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

On a clean setup, reject the resolution, then check the repeat.

### Opening notification and payload

Convert payload to domain action. Check the settings before application and process once at cold start.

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

**Check your changes**

Re-delivery the same event and check for no duplication.

## Verify the result

Check resolution, token update, click after a cold start and suppress doubles.

## What FFCrate supports

Expo Push Service and its receipt API are not part of the FFCrate SDK. APNs and Web Push require a server configuration.

[FFCrate documentation](/api/#ffcrate-notifications) · [Primary source](https://docs.expo.dev/versions/latest/sdk/notifications/)
