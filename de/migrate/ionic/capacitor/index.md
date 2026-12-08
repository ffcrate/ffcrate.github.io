# Kondensator → FFCrate

UI-Tulkit · Benötigen Sie einen Adapter

17.215 GitHub-Sterne bei 2026-12-04. [Indikatorquelle](https://github.com/ionic-team/capacitor)

## API-Zuordnung

| Im Originalentwurf | Im FFCrate |
| --- | --- |
| `registerPlugin, Plugins, requestPermissions` | OS-Modul, Anfrage/Antwort |
| `addListener, capacitor.config, deep links` | `BuildProperties, host lifecycle, DeepLinks` |

## Funktion portieren

Zerlegen Sie die Plugins für Berechtigungen, Benachrichtigungen, Dateien und Systemfunktionen. Wählen Sie für jeden das FFCrate-Paket oder einen streng typisierten nativen Rahmen aus und konfigurieren Sie die Host-Manifeste.

### Plugins, Anfragen und Berechtigungen

Für jedes Plugin migrieren Sie die Methode, die erforderlichen Berechtigungen und das Verhalten ohne Implementierung.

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

Rufen Sie die Methode auf dem unterstützten Gerät und im Web auf.

### Konfiguration, Aktivität und Events

Verknüpfen Sie das Abonnement mit einem Fenster oder Prozess und das resultierende Ereignis mit einem Domänenbefehl.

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

Liefern Sie eine Nachricht bei einem kalten und warmen Start.

## Ergebnis prüfen

Wiedergabeerlaubnis verweigert, mangelnde Fähigkeit, Rückkehr in den Vordergrund und historische tiefe Verbindung.

## Was FFCrate unterstützt

Capacitor Plugins und WebView Bridge laufen nicht in FFCrate.

[FFCrate-Dokumentation](/de/api/#ffcrate-system) · [Primärquelle](https://capacitorjs.com/docs)
