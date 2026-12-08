# URLSession → FFCrate

APIs und Standards · Teilabdeckung

## API-Zuordnung

| Im Originalentwurf | Im FFCrate |
| --- | --- |
| `URLSession.data(for:), URLRequest` | HTTP-Port und Ergebnis |
| `background session, downloadTask, resumeData` | ffcrate-transfer, Staging und Journal |

## Funktion portieren

Speichern Sie die URLSession-Konfiguration, die Delegierten- und Hintergrundsitzungs-ID als Teil des Apple-Hosts. Für die App streamen Sie zu ffcrate-transfer und hinterlassen Sie Serveranforderungen an einen dedizierten Adapter.

### Task, URLRequest und HTTP-Status

Nehmen Sie die Timeout- und Delegiertenverarbeitung aus der Benutzeroberfläche heraus. Für allgemeine Methoden speichern Sie den nativen Transport hinter dem Vertrag.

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

Vergleichen Sie Redirect, 304 und Netzwerkfehler.

### Dateien, ETags und Recovery

Zum Herunterladen nach der Sperrung verwenden Sie das unterstützte OS-Backend. Speichern Sie den Checkpoint vor der Übertragung des Eigentums, veröffentlichen Sie die Datei nach der Überprüfung.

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

Stoppen Sie die Anwendung und überprüfen Sie das Ergebnis, nachdem es zurückgegeben wurde.

## Ergebnis prüfen

Überprüfen Sie die Arbeit nach der Suspendierung, die erneute Auslieferung der Delegierten beim Neustart und die Reaktion auf den neuen ETag.

## Was FFCrate unterstützt

FFCrate deckt das Download-Skript ab. HTTP-Cookies/Auth und benutzerdefinierte Sitzungsdelegierte werden hinter der Bridge gespeichert.

[FFCrate-Dokumentation](/de/api/#ffcrate-transfer) · [Primärquelle](https://developer.apple.com/documentation/foundation/urlsession)
