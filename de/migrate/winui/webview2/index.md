# Microsoft Edge WebView2 FFCrate

SDK · Benötigt einen Adapter

## API-Zuordnung

| Im Originalentwurf | Im FFCrate |
| --- | --- |
| `CoreWebView2, Source, NavigationStarting` | `ffcrate-webview, allowlist origin` |
| `WebMessageReceived, PostWebMessageAsJson` | WebView Bridge und typisierte Payload |

## Funktion portieren

Übertragen von FFI zu WebView2, Origin, injizierten Skripten und Nachrichtenschema auf die Anwendungsschemaebene. FFCrate, aktivieren Sie die entsprechende Plattform-Funktion.

### Eingebaute Seiten und Herkunft

Überprüfen Sie die WebView2-Konfiguration und die Laufzeitverfügbarkeit auf Windows . Geben Sie die gültigen Adressen separat im Tab an.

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

Vergleichen Sie die erlaubte Adresse, unbekannte Weiterleitung und fehlende Komponente.

### Nachrichten und native Teams

Speichern Sie die Quellenverifizierung der Nachricht vor dem Dekodieren und fügen Sie den Fehler zur unbekannten Anforderung zum Satz von getippten Aktionen hinzu.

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

Lehnen Sie das Ereignis von jemand anderem Herkunft und senden Sie eine Mitarbeiter-Antwort an die Benutzeroberfläche.

## Ergebnis prüfen

Schauen Sie sich das neue Benutzerprofil, die Allowlist-URL, Cross-Origin-Posts an und behandeln Sie keine Laufzeit.

## Was FFCrate unterstützt

WebView2 verwendet die Systemumgebung auf Windows . Ein vollständiger Browser ist nicht in der Binärdatei FFCrate enthalten.

[FFCrate-Dokumentation](/de/api/#ffcrate-webview) · [Primärquelle](https://learn.microsoft.com/en-us/microsoft-edge/webview2/)
