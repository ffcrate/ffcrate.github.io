# Elektron-Log → FFCrate

Bibliothek · Teilabdeckung

1.478 GitHub-Sterne bei 2026-12-04. [Indikatorquelle](https://github.com/megahertz/electron-log)

## API-Zuordnung

| Im Originalentwurf | Im FFCrate |
| --- | --- |
| `log.transports.file, log.level` | Lokaljournal und Assembly ID |
| `main/renderer logs, scope` | Host-Diagnose und typisierte Ausfuhr |

## Funktion portieren

Notieren Sie Renderer/Hauptkontexte, Dateiebenen und Rotation. Verschieben Sie Lebenszyklusereignisse in Journal und hinterlassen Sie einen benutzerlesbaren Diagnosebefehl.

### Records, Levels und Version

Kategorien und Felder auf strukturierte Ereignisse reduzieren, das explizite Feld zusammenstellen, um das Journal mit den Charakteren zu verknüpfen.

`release_input.rs`

```rust
use std::path::Path;

struct Release<'a> {
    platform: &'a str,
    version: &'a str,
    signed_bundle: &'a Path,
}

fn accept(manifest: &Release<'_>, expected_platform: &str) -> Result<(), &'static str> {
    if manifest.platform != expected_platform || manifest.version.is_empty() {
        return Err("release does not match the selected platform");
    }
    if !manifest.signed_bundle.is_file() {
        return Err("missing signed bundle");
    }
    Ok(())
}
```

**Änderungen überprüfen**

Vergleichen Sie die neue Aufnahme-, Neustart- und Artefaktversion.

### Erhebung und Ausfuhr des Berichts

Speichern Sie die Fenster- und Prozess-Tags in einem Protokoll und senden Sie das Entladen an einen expliziten Befehl, nachdem die Felder gefiltert wurden.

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

Überprüfen Sie den lokalen Bericht aus zwei Fenstern und verstecken Sie sensible Felder.

## Ergebnis prüfen

Überprüfen Sie die Erhaltung der neuesten Ereignisse nach dem Absturz und das Fehlen von Geheimnissen in den exportierten Feldern.

## Was FFCrate unterstützt

Der Aggregationsserver und die Anwendungsprotokollierungskontexte bleiben Teil der Anwendung.

[FFCrate-Dokumentation](/de/api/#ffcrate-diagnostics) · [Primärquelle](https://github.com/megahertz/electron-log)
