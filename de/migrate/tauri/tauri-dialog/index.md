# Tauri Dialog → FFCrate

Bibliothek · Teilabdeckung

1595.452 npm · @tauri-apps/plugin-dialog downloads für 2026-11-26 – 2026-12-02. [Indikatorquelle](https://api.npmjs.org/downloads/point/2026-11-26:2026-12-02/@tauri-apps/plugin-dialog)

## API-Zuordnung

| Im Originalentwurf | Im FFCrate |
| --- | --- |
| `open, filters, directory` | ffcrate-pickers und typisierte Anfrage |
| `save, ask, confirm` | System Picker, Dialog, inszenierte Datei |

## Funktion portieren

Passen Sie open/save, Dokumenttypen, Multiple Choice und die Quelle des Standardordners an.

### Auswahl der zu öffnenden Datei

Geben Sie den Typ der ausgewählten Ressource an und filtern Sie nach OS. Verarbeiten Sie das Ergebnis der Kündigung getrennt von der nicht verfügbaren Funktion.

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

Überprüfen Sie die Auswahl, Stornierung und Nichtverfügbarkeit der Picker auf dem Host.

### Aufbewahrung und Bestätigung

Speichern Sie einen eindeutigen Namen, eine Erweiterungsprüfung und eine Ersetzungsanfrage: Veröffentlichen Sie Inhalte, die bereits unter Berücksichtigung der Betriebssystemregeln verifiziert wurden.

`staged_file.rs`

```rust
use std::{fs, io, path::Path};

fn validate_and_publish(
    staged: &Path,
    destination: &Path,
    verify: impl FnOnce(&Path) -> io::Result<()>,
) -> io::Result<()> {
    verify(staged)?;
    fs::File::open(staged)?.sync_all()?;
    fs::rename(staged, destination)
}
```

**Änderungen überprüfen**

Überprüfen Sie die Weigerung, überzuschreiben und in einem nicht zugänglichen Ordner zu speichern.

## Ergebnis prüfen

Überprüfen Sie die Stornierung, wählen Sie mehrere Dateien aus und nehmen Sie auf, nachdem Sie einen Pfad explizit ausgewählt haben.

## Was FFCrate unterstützt

Dateizugriff und Systemberechtigungen hängen von der Plattform ab.

[FFCrate-Dokumentation](/de/api/#ffcrate-pickers) · [Primärquelle](https://v2.tauri.app/plugin/dialog/)
