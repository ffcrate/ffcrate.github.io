# Ktor Client FFCrate

Bibliothek · Benötigt einen Adapter

14.587 GitHub · Ktor Sterne bei 2026-12-04. [Indikatorquelle](https://github.com/ktorio/ktor)

## API-Zuordnung

| Im Originalentwurf | Im FFCrate |
| --- | --- |
| `HttpClient, defaultRequest, ContentNegotiation` | HTTP Port und DTO Codec |
| `HttpRequestRetry, suspend, cancel` | Request ID, Retry Verarbeitung und Stornierung |

## Funktion portieren

Speichern Sie Anfrage/Antwort-Vertrag, Engine, ContentNegotiation, Auth und Löschung. Für Dateien verwenden Sie ffcrate-transfer. Für APIs portieren Sie den Netzwerkadapter unter Vertrag oder lassen Sie Ktor außerhalb von KMP.

### HttpClient und Plugins

Legen Sie die Logik von Content-Type, Headern und Timeout mit dem Adapter fest. Bewegen Sie den Client-Codec mit Anfragen und Antworten separat.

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

Überprüfen Sie den ungültigen JSON, 403 und den installierten Header.

### Coroutines, Retry und Warteschlangen

Speichern Sie die Regeln für die Wiederholung nach Methode und Grund für den Fehler, insbesondere für die Aufzeichnung: Eine veraltete Antwort sollte die Ansicht nicht ersetzen.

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

Wiederholen Sie das Timeout und prüfen Sie, ob keine doppelte Mutation vorliegt.

## Ergebnis prüfen

Überprüfen Sie die getippte Teleresponse, CORS, Cookies, wiederholen Sie nach 401 und Timeout.

## Was FFCrate unterstützt

Es gibt kein gemeinsames Äquivalent von Plugin-Pipeline und WebSocket API in ffcrate-http.

[FFCrate-Dokumentation](/de/api/#ffcrate-http) · [Primärquelle](https://ktor.io/docs/client-create-new-application.html)
