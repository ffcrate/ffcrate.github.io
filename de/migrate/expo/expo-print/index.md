# Expo Print → FFCrate

Bibliothek · Teilabdeckung

1.333.689 npm · Downloads von Expo-Prints für 2026-11-26 – 2026-12-02. [Indikatorquelle](https://api.npmjs.org/downloads/point/2026-11-26:2026-12-02/expo-print)

## API-Zuordnung

| Im Originalentwurf | Im FFCrate |
| --- | --- |
| `printAsync({ uri }), PDF` | `ffcrate-print::pdf, Source` |
| `printToFileAsync, html, margins` | Vorbereitung von PDF und Staged Publizieren |

## Funktion portieren

Separate Dokumentengenerierung, PDF-Vorschau und Druck. Für ein fertiges PDF öffnen Sie einen Systemdialog, exportieren Sie HTML nach PDF durch separate Server oder Plattform.

### PDF und Dokumente drucken

Übertragen Sie die Quelle als überprüfbare Quelle und betrachten Sie das Ergebnis als systemische Antwort.

`print.rs`

```rust
#[cfg(feature = "document-services")]
use ffcrate::{
    print,
    system::{Reply, Request, Source, Status},
};

#[cfg(feature = "document-services")]
fn print_order(path: &str) -> Option<Request> {
    let document = Source::new(path)?;
    Some(print::pdf(52, &document, "Orders"))
}

#[cfg(feature = "document-services")]
fn print_result(reply: &Reply) -> &'static str {
    match reply.status {
        Status::Ready => "Print request accepted",
        Status::Cancelled => "Cancelled",
        _ => "Printing unavailable",
    }
}

#[cfg(feature = "document-services")]
fn print_command(path: &str) -> Option<ffcrate::WindowCommand> {
    Some(print_order(path)?.into())
}
```

**Änderungen überprüfen**

Überprüfen Sie, ob Sie den Systemdialog und die PDF-Datei mit mehreren Seiten abbrechen möchten.

### HTML-Ausgabe und temporäre Datei

Speichern Sie die HTML-Druckvorlage in einem geeigneten PDF-Generator, bevor Sie die temporäre Datei drucken und ihre Integrität überprüfen.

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

Vergleichen Sie Felder, Seitenumbrüche und das Laden von Offline-Bildern.

## Ergebnis prüfen

Überprüfen Sie den A4 und den Buchstaben, die Feldgröße, die Annullierung und den Ausfall des ausgewählten Druckers.

## Was FFCrate unterstützt

Das universelle HTML-Browser-Layout in PDF ist in ffcrate-print nicht enthalten.

[FFCrate-Dokumentation](/de/api/#ffcrate-print) · [Primärquelle](https://docs.expo.dev/versions/latest/sdk/print/)
