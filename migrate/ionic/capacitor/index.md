# Capacitor → FFCrate

UI-tulkit · Need an adapter

17,215 GitHub stars at 2026-12-04. [Source of indicator](https://github.com/ionic-team/capacitor)

## API mapping

| In the original draft | In the FFCrate |
| --- | --- |
| `registerPlugin, Plugins, requestPermissions` | OS module, Request/Reply |
| `addListener, capacitor.config, deep links` | `BuildProperties, host lifecycle, DeepLinks` |

## Port the feature

Disassemble the plugins for permissions, notifications, files and system capabilities. For each, select the FFCrate package or a strictly typed native border and configure the host manifestos.

### Plugins, requests and permissions

For each plugin, migrate the method, required permissions, and behavior without implementation.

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

Call the method on the supported device and the Web.

### Configuration, Activity and Events

Link the subscription to a window or process and the resulting event to a domain command. Check the cold-start deep link.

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

Deliver one message at a cold and warm start.

## Verify the result

Replay permission denied, lack of capability, return to foreground and historical deep link.

## What FFCrate supports

Capacitor plugins and WebView bridge do not run in FFCrate.

[FFCrate documentation](/api/#ffcrate-system) · [Primary source](https://capacitorjs.com/docs)
