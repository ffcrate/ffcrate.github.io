# Microsoft Edge WebView2 → FFCrate

SDK · Needs an adapter

## API mapping

| In the original draft | In the FFCrate |
| --- | --- |
| `CoreWebView2, Source, NavigationStarting` | `ffcrate-webview, allowlist origin` |
| `WebMessageReceived, PostWebMessageAsJson` | WebView Bridge and Typed Payload |

## Port the feature

Transfer FFI to WebView2, origin, injected scripts, and message schema to the application schema layer. When embedded in FFCrate, enable the appropriate platform feature.

### Built-in pages and origin

Check WebView2 configuration and runtime availability on Windows. Separately specify valid addresses within the tab.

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

Compare permissioned address, unknown redirect, and lack of component.

### Messages and native teams

Save the source verification of the message before decoding. Add the failure to the unknown request to the set of typed actions.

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

Reject the event from someone else’s origin and send a staff response to the UI.

## Verify the result

Check out the new user profile, allowlist URL, cross-origin posts, and handle no runtime.

## What FFCrate supports

WebView2 uses the system environment on Windows. A full browser is not included in the FFCrate binary.

[FFCrate documentation](/api/#ffcrate-webview) · [Primary source](https://learn.microsoft.com/en-us/microsoft-edge/webview2/)
