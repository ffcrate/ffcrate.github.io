# Tauri-Befehle / WebView → FFCrate

APIs und Standards benötigen einen Adapter

113,498 GitHub · Tauri Sterne bei 2026-12-04. [Indikatorquelle](https://github.com/tauri-apps/tauri)

## API-Zuordnung

| Im Originalentwurf | Im FFCrate |
| --- | --- |
| `invoke, command, tauri::State` | Klares Team und Services |
| `WebviewWindow, capabilities` | `WindowSpec, ffcrate-webview, system Request` |

## Funktion portieren

Trennen Sie das Fenster, den Aufruf, den Ursprung und die Pfad-Handler. Lassen Sie eine isolierte Seite beim WebView-System und erstellen Sie ein versioniertes Nachrichtenprotokoll.

### Invoke, Teamtypen und State

Implementieren Sie die Rust-Dienste vom Host und überprüfen Sie die WebView-Serialisierung an der Grenze.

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

Lehnt willkürliche Nutzlast ab und führt regelmäßig durch.

### Webfenster und Systemschnittstellen

Öffnen Sie den Bildschirm mit dem fertigen Rust-Baum im UI-Host.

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

Überprüfen Sie die Anforderung für eine unbekannte Operation und das Fenster ohne die erforderliche Fähigkeit.

## Ergebnis prüfen

Suchen Sie nach verbotenem Ursprung, unbekanntem Befehl und Schließen von WebView, wenn Sie dies aktiv anfordern.

## Was FFCrate unterstützt

Tauri-Fähigkeiten und ABI-Aufrufe werden nicht importiert. Windows Build WebView2 benötigt eine unterstützte Systemumgebung.

[FFCrate-Dokumentation](/de/api/#ffcrate-webview) · [Primärquelle](https://v2.tauri.app/concept/architecture/)
