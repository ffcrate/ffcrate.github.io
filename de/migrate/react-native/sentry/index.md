# Sentry → FFCrate

Bibliothek · Teilabdeckung

1.828 GitHub · Eintrag für React Native Stars bei 2026-12-04. [Indikatorquelle](https://github.com/getsentry/sentry-react-native)

## API-Zuordnung

| Im Originalentwurf | Im FFCrate |
| --- | --- |
| `breadcrumbs, release, environment` | Journal, Assemblys Metadaten und Exportgrenze |
| `captureException, beforeSend, symbolication` | Lokaler Bericht, Filter und Exportgrenze |

## Funktion portieren

Übertragen Sie die Breadcrumbs und die Build-ID in Ihr lokales Journal, aktivieren Sie die Gebühr für die gewünschten Plattformereignisse. Export und Serversymbolik verbinden sich an der Produktgrenze.

### Veranstaltungen, Magazin und Version

Definieren Sie das lokale Ereignisdiagramm und die Symbolisierungsmethode entsprechend der Version, lassen Sie die Aggregation und die Benachrichtigungen in Integration mit dem ausgewählten Dienst.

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

Stellen Sie sicher, dass der Datensatz der neuen Version dem gewünschten Build entspricht.

### Fehler, Privatsphäre und Entladen

Speichern Sie den Ereignistyp, den Status und den verfügbaren Build-Link. Filtern Sie die Werte vor der Aufzeichnung und dem Senden unter einem expliziten Vertrag.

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

Erstellen Sie einen Testfehler, nehmen Sie den Bericht nach dem Neustart auf und vergleichen Sie die Tarnfelder.

## Ergebnis prüfen

Notieren Sie den Drop im Testprozess, überprüfen Sie die Wiederherstellung des Logs und passen Sie die Symbole der Build-Version an.

## Was FFCrate unterstützt

FFCrate verfügt über eine lokale Diagnose, und Aggregation, Symbolisierung und Tracing zwischen Diensten bleiben die externe Kontur.

[FFCrate-Dokumentation](/de/api/#ffcrate-diagnostics) · [Primärquelle](https://docs.sentry.io/platforms/react-native/)
