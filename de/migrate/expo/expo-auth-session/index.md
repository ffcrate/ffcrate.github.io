# Expo AuthSessions → FFCrate

Bibliothek · Kann umgezogen werden

2.826.838 npm · Downloads der Expo-Auth-Sitzung für 2026-11-26 – 2026-12-02. [Indikatorquelle](https://api.npmjs.org/downloads/point/2026-11-26:2026-12-02/expo-auth-session)

## API-Zuordnung

| Im Originalentwurf | Im FFCrate |
| --- | --- |
| `useAuthRequest, makeRedirectUri` | Sessions::begin, Client, registrierte URL |
| `promptAsync result, code verifier, redirect` | `Sessions::complete, Completion, exchange_form` |

## Funktion portieren

Match Callback und Code-Austausch auf dem bestehenden Backend, konfigurieren Redirect URI, PKCE und Zustand in der ffcrate-auth-session, registrieren Deep Link und persistent One-Shot-Retouren.

### Anforderungseinstellungen und Browser

Legen Sie den Umleitungs-URI und den OAuth-Client für die Plattform separat fest und führen Sie die Browsersitzung als Systemfunktion aus.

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

Überprüfen Sie die URLs auf den Ziel-Hosts und stornieren Sie die Benutzeranmeldung.

### Staat, PKCE und Cold Return

Überprüfen Sie die erste Sitzung und die Lebensdauer, tauschen Sie den Code separat aus und speichern Sie den verarbeiteten Rückruf wie bereits verbraucht.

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

**Änderungen überprüfen**

Wiederholen Sie den Rückruf, vergleichen Sie den falschen Zustand und die abgelaufene Lebenszeit.

## Ergebnis prüfen

Überprüfen Sie Abbrechen, falschen Zustand, wiederholen Sie den Rückruf nach dem Neustart und korrektes Routing aus dem Browser.

## Was FFCrate unterstützt

Der Anbieter und der Austausch des Codes für den Token verbleiben unter dem Anwendungsvertrag.

[FFCrate-Dokumentation](/de/api/#ffcrate-auth-session) · [Primärquelle](https://docs.expo.dev/versions/latest/sdk/auth-session/)
