# Dio → FFCrate

Bibliothek · Benötigt einen Adapter

12.844 GitHub-Sterne bei 2026-12-04. [Indikatorquelle](https://github.com/cfug/dio)

## API-Zuordnung

| Im Originalentwurf | Im FFCrate |
| --- | --- |
| `Dio, BaseOptions, Interceptors` | HTTP Port und Rust Middleware Policy |
| `CancelToken, onReceiveProgress` | Stornierung von Transport-, ID- und Fortschrittsveranstaltungen |

## Funktion portieren

Speichern Sie Autorisierungsrichtlinien, Timeout, Retry, Interceptors und Stornierung für freigegebene HttpClient-Anwendungen. verwenden Sie für größere Dateien ffcrate-transfer mit SHA-256-Verifizierung.

### BaseOptions, Header und Interceptoren

Legen Sie die Basis-URL und den Auth-Header in den Clientadapter, die Statusverarbeitung in Ergebnis und bestätigen Sie die Methoden- und Header-Unterstützung für jeden Host.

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

Vergleichen Sie 2xx, Timeout und 401 mit festen Transport.

### CancelToken und Progress

Stornieren Sie den IO wo möglich.Das Modell überprüft die ID separat, damit eine verspätete Antwort keine andere Bestellung aktualisiert.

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

Stoppen Sie das Herunterladen beim Verlassen und geben Sie eine verspätete Antwort ab.

## Ergebnis prüfen

Führen Sie das Refresh-Token genau einmal aus, Time-Out, wiederholen Sie die Anforderung, ändern Sie das Netzwerk und stornieren Sie die Übertragung.

## Was FFCrate unterstützt

Der aktuelle ffcrate-http konzentriert sich auf HTTPS-Downloads und begrenzte Testversionen. Es gibt keine vollständige HTTP API mit Abfangpipeline.

[FFCrate-Dokumentation](/de/api/#ffcrate-http) · [Primärquelle](https://pub.dev/packages/dio)
