# Expo Notifications → FFCrate

Bibliothek · Teilabdeckung

10,185,132 npm · Downloads für 2026-11-26 – 2026-12-02. [Indikatorquelle](https://api.npmjs.org/downloads/point/2026-11-26:2026-12-02/expo-notifications)

## API-Zuordnung

| Im Originalentwurf | Im FFCrate |
| --- | --- |
| `requestPermissionsAsync, Android channels` | ffcrate-notifications, Hostberechtigungen |
| `notification response, data.url` | Deeplinks und verifizierte Nachrichten |

## Funktion portieren

Lokale Benachrichtigungen, Abonnements, Aktionskategorien und Routen von der Nutzlast abgleichen. Wählen Sie für die Fernzustellung den Leiter jedes Hosts aus und aktualisieren Sie die Token auf dem Server.

### Genehmigungen und Kanäle

Verknüpfen Sie Kanal, Berechtigung und Opt-Out-Verarbeitung mit einem bestimmten Betriebssystem. Überprüfen Sie die Plattformeinträge des Manifests.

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

Bei einem sauberen Setup lehnen Sie die Auflösung ab und überprüfen dann die Wiederholung.

### Öffnungsmeldung und Nutzlast

Payload in Domänenaktion konvertieren: Überprüfen Sie die Einstellungen vor der Anwendung und Verarbeitung einmal beim Kaltstart.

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

Liefern Sie das gleiche Ereignis erneut und prüfen Sie, ob keine Duplizierung vorliegt.

## Ergebnis prüfen

Überprüfen Sie die Auflösung, das Token-Update, klicken Sie nach einem Kaltstart und unterdrücken Sie Doppel.

## Was FFCrate unterstützt

Der Expo Push Service und sein Empfang API sind nicht Teil des FFCrate SDK. APNs und Web Push erfordern eine Serverkonfiguration.

[FFCrate-Dokumentation](/de/api/#ffcrate-notifications) · [Primärquelle](https://docs.expo.dev/versions/latest/sdk/notifications/)
