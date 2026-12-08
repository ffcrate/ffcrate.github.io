# AFNetworking: FFCrate

Bibliothek · Benötigt einen Adapter

33.311 GitHub Sterne bei 2026-12-04. [Indikatorquelle](https://github.com/AFNetworking/AFNetworking)

## API-Zuordnung

| Im Originalentwurf | Im FFCrate |
| --- | --- |
| `AFHTTPSessionManager, AFJSONResponseSerializer` | HTTP Port und Parse Ergebnis |
| `downloadTask, NSProgress, cancel` | FFCrate Übertragung, Staging, Identität |

## Funktion portieren

Speichern Sie NSURLSession-Verträge und Antwort-Serialisierung, während Sie den Bildschirm verschieben, sich Zeit nehmen, den Dienst wiederholen und Fehler ausführen und ffcrate-transfer für große Downloads verbinden.

### Session Manager und Serialisierung

Verschieben Sie baseURL- und Serialisierungsregeln, teilen Sie Status und Fehler in den Rust-Funktionen des Clients.

`http_client.rs`

```rust
use std::{collections::BTreeMap, time::Duration};

struct Request {
    method: &'static str,
    path: String,
    headers: BTreeMap<&'static str, String>,
    body: Vec<u8>,
    timeout: Duration,
}

struct Response {
    status: u16,
    body: Vec<u8>,
}

#[derive(Debug, PartialEq, Eq)]
enum Error {
    Transport(String),
    Status(u16),
}

// Supply an OS or browser adapter with your request/response semantics.
trait Http {
    fn send(&self, request: Request) -> Result<Response, String>;
}

fn load_order(http: &dyn Http, id: u64, token: &str) -> Result<Vec<u8>, Error> {
    let response = http
        .send(Request {
            method: "GET",
            path: format!("/api/orders/{id}"),
            headers: BTreeMap::from([
                ("accept", "application/json".to_owned()),
                ("authorization", format!("Bearer {token}")),
            ]),
            body: Vec::new(),
            timeout: Duration::from_secs(8),
        })
        .map_err(Error::Transport)?;
    match response.status {
        200..=299 => Ok(response.body),
        status => Err(Error::Status(status)),
    }
}
```

**Änderungen überprüfen**

Vergleichen Sie 200, 404 und inkompatible Content-Type.

### Abbrechen, Fortschritt und Dateien

Halten Sie den Fortschritt vom endgültigen Pfad getrennt. Überprüfen Sie die Daten vor der Veröffentlichung, klare Staging auf Ihrer Politik, wenn abgebrochen.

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

Abbrechen des Downloads bei 50% und überprüfen Sie, ob die alte Datei intakt ist.

## Ergebnis prüfen

Vergleichen Sie das Abbrechen einer Anforderung, wenn der Controller geschlossen ist, und das Neustarten mit einer teilweise heruntergeladenen Datei.

## Was FFCrate unterstützt

Das Projekt wird archiviert. Bei der Migration der Verkehrslogik konzentrieren Sie sich auf die unterstützte Systembindung.

[FFCrate-Dokumentation](/de/api/#ffcrate-http) · [Primärquelle](https://github.com/AFNetworking/AFNetworking)
