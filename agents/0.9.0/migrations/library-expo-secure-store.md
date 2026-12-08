# Expo SecureStore → FFCrate

Library · Partial coverage

12,116,240 npm · expo-secure-store downloads for 2026-11-26 – 2026-12-02. [Source of indicator](https://api.npmjs.org/downloads/point/2026-11-26:2026-12-02/expo-secure-store)

## API mapping

| In the original draft | In the FFCrate |
| --- | --- |
| `setItemAsync, requireAuthentication` | ffcrate-secrets and local authorization |
| `keychainService, access groups, backup` | Relocation within an authorized storage facility |

## Port the feature

Move the logical names and key limitations to ffcrate-secrets. For older entries, organize a verifiable migration in a version that has the same access to Keychain or Keystore.

### Keys and access policy

Match namespace, key, and host. Check for system vault availability and contract reauthorization.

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

Check for inaccessible vault, biometrics cancellation, and key removal.

### Switch between keychain/key store versions

Export only the version and the status sign. Move the secrets through the internal API in the app with the right access or request re-entry.

`versioned_import.rs`

```rust
use std::collections::BTreeMap;

#[derive(Default, Debug, PartialEq, Eq)]
struct Preferences {
    compact: bool,
    limit: u32,
}

fn read_export(fields: &BTreeMap<String, String>) -> Result<Preferences, &'static str> {
    if fields.get("version").map(String::as_str) != Some("1") {
        return Err("unsupported export version");
    }
    Ok(Preferences {
        compact: fields
            .get("compact")
            .ok_or("missing compact")?
            .parse()
            .map_err(|_| "invalid compact flag")?,
        limit: fields
            .get("limit")
            .ok_or("missing limit")?
            .parse()
            .map_err(|_| "invalid page limit")?,
    })
}
```

**Check your changes**

Check the upgrade with the saved session and the refusal with an unavailable key.

## Verify the result

Check for reinstalling, updating, changing biometrics, and not exporting secrets to conventional storage.

## What FFCrate supports

Keychain groups and Android aliases depend on the identity of the app. The browser does not promise the same security model.

[FFCrate documentation](/api/#ffcrate-secrets) · [Primary source](https://docs.expo.dev/versions/latest/sdk/securestore/)
