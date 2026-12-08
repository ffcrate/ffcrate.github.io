# Retrofit / OkHttp → FFCrate

Bibliothek · Benötigt einen Adapter

43.945 GitHub · Retrofit-Sterne bei 2026-12-04. [Indikatorquelle](https://github.com/lysine-dev/retrofit)

## API-Zuordnung

| Im Originalentwurf | Im FFCrate |
| --- | --- |
| `@GET, @Path, Converter, OkHttp Interceptor` | HTTP-Port, DTO und allgemeine Header |
| `Call.cancel, enqueue, retryOnConnectionFailure` | Annullierungsadapter und Start-ID |

## Funktion portieren

Speichern Sie annotierte Methodenverträge, ungültige Felder, Serialisierung und Fehlercodes: Übersetzen Sie Aufrufe an die Rust-Schnittstelle des Repositorys und überlassen Sie den Transport dem konfigurierten Host, bis der API implementiert ist.

### Signaturen, Konverter und Interceptoren

Trassenparameter, Antworttyp und Header in die Rust-Funktion einfügen. Körperverarbeitungswandler an der Grenze lassen.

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

Vergleichen Sie Bindeparameter, Status und Decodierungsfehler.

### Abbrechen, Wiederholen und Fehleraufruf

Ändern Sie nicht das Verhalten von Mutationen während des Timeouts, stornieren Sie den aktiven Schlüssel und überprüfen Sie die verspätete Reaktion erneut.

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

Simulieren Sie das Timeout mit wiederholtem GET und stornieren Sie vor der Antwort.

## Ergebnis prüfen

Vergleichen Sie den Aufruf an auth, das Refresh-Token, den Multipart, das Antwort-Timeout und die Stornierung beim Navigieren.

## Was FFCrate unterstützt

Full Retrofit-ähnliche HTTP-APIs und Abfangjäger sind noch nicht in ffcrate-http enthalten.

[FFCrate-Dokumentation](/de/api/#ffcrate-http) · [Primärquelle](https://github.com/square/retrofit)
