# Expo AuthSession → FFCrate

Library · Can be moved

2,826,838 npm · expo-auth-session downloads for 2026-11-26 – 2026-12-02. [Source of indicator](https://api.npmjs.org/downloads/point/2026-11-26:2026-12-02/expo-auth-session)

## API mapping

| In the original draft | In the FFCrate |
| --- | --- |
| `useAuthRequest, makeRedirectUri` | Sessions::begin, Client, registered URL |
| `promptAsync result, code verifier, redirect` | `Sessions::complete, Completion, exchange_form` |

## Port the feature

Match callback and code exchange on the existing backend, configure redirect URI, PKCE and state in the ffcrate-auth-session, register deep link and persistent one-shot returns.

### Request settings and browser

Set the redirect URI and OAuth client separately for the platform. Run the browser session as a system capability.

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

Check the URLs on the target hosts and cancel user login.

### State, PKCE and Cold Return

Check the initial session and the lifespan, exchange the code separately, and save the processed callback as already consumed.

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

Repeat the callback, compare the wrong state and the expired time of life.

## Verify the result

Check cancel, incorrect state, repeat callback after restart and correct routing from the browser.

## What FFCrate supports

The provider and the exchange of the code for the token remain under the application contract.

[FFCrate documentation](/api/#ffcrate-auth-session) · [Primary source](https://docs.expo.dev/versions/latest/sdk/auth-session/)
