# Tauri commands / WebView → FFCrate

APIs and Standards Need an Adapter

113,498 GitHub · Tauri stars at 2026-12-04. [Source of indicator](https://github.com/tauri-apps/tauri)

## API mapping

| In the original draft | In the FFCrate |
| --- | --- |
| `invoke, command, tauri::State` | clear team and Services |
| `WebviewWindow, capabilities` | `WindowSpec, ffcrate-webview, system Request` |

## Port the feature

Separate the window, the invocation, the origin, and the path handlers. Leave an isolated page to the WebView system and create a versioned message protocol.

### Invoke, Team Types and State

Keep a narrow set of allowed messages. Implement Rust services from the host, and check WebView serialization at the border.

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

Reject arbitrary payload and perform regular.

### Web window and system interfaces

Open the screen with the ready-made Rust tree in the UI host. For the rest of WebView, configure rights and messages by origin.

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

Check the request for an unknown operation and the window without the required capability.

## Verify the result

Check for Prohibited Origin, Unknown Command, and Closing WebView when you actively request it.

## What FFCrate supports

Tauri capabilities and invoke ABI are not imported. Windows build WebView2 needs a supported system environment.

[FFCrate documentation](/api/#ffcrate-webview) · [Primary source](https://v2.tauri.app/concept/architecture/)
