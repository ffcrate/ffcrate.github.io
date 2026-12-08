# Expo FileSystem FFCrate

Bibliothek · Teilabdeckung

17.230.652 npm · Downloads des Exo-Dateisystems für 2026-11-26 – 2026-12-02. [Indikatorquelle](https://api.npmjs.org/downloads/point/2026-11-26:2026-12-02/expo-file-system)

## API-Zuordnung

| Im Originalentwurf | Im FFCrate |
| --- | --- |
| `File, Directory, Paths` | ffcrate-files, Verzeichnistyp und inszeniertes Schreiben |
| `downloadFileAsync, DownloadResumable` | ffcrate-transfer, HTTP Range, log |

## Funktion portieren

Nehmen Sie ffcrate-files für Pfade, ffcrate-blob für Segmente und ffcrate-transfer für das Andocken.

### Pfade und Datensätze Datei/FileSystem

Separate Dokumente, Cache und temporäre Dateien: Speichern Sie die Staging im Zielverzeichnis, so dass die Atompublikation innerhalb des Dateisystems funktioniert.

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

Simulieren Sie den Validierungsfehler und stellen Sie sicher, dass sich die endgültige Datei nicht geändert hat.

### Download, Pause und Wiederaufnahme

Speichern Sie die Boot-ID und überprüfen Sie ETag/Range vor dem Andocken.

`query_result.rs`

```rust
#[derive(Default)]
struct Query<T> {
    active: u64,
    result: Option<Result<T, String>>,
}

impl<T> Query<T> {
    fn start(&mut self) -> u64 {
        self.active += 1;
        self.active
    }

    fn finish(&mut self, ticket: u64, result: Result<T, String>) -> bool {
        if self.active != ticket {
            return false;
        }
        self.result = Some(result);
        true
    }
}
```

**Änderungen überprüfen**

Starten Sie mitten im Download neu und überprüfen Sie den endgültigen Hash.

## Ergebnis prüfen

Überprüfen Sie Stornierung, Cache-Validatoren, SHA-256 und Wiederaufnahme nach dem Neustart, separat System-URIs testen.

## Was FFCrate unterstützt

Das Web verwendet ein Browsermodell und speichert Downloads. Lokale Pfade und SAF URIs verhalten sich anders.

[FFCrate-Dokumentation](/de/api/#ffcrate-files) · [Primärquelle](https://docs.expo.dev/versions/latest/sdk/filesystem/)
