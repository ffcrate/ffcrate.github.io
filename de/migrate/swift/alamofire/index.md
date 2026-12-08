# Alamofire: FFCrate

Bibliothek · Benötigt einen Adapter

42.396 GitHub-Sterne bei 2026-12-04. [Indikatorquelle](https://github.com/Alamofire/Alamofire)

## API-Zuordnung

| Im Originalentwurf | Im FFCrate |
| --- | --- |
| `AF.request, validate, responseDecodable` | HTTP-Port und Statusüberprüfung |
| `RequestInterceptor, RetryPolicy, cancel` | explizite Politik der Wiederholung und ID |

## Funktion portieren

Verschieben Sie die Request Builder, Response Validation, Retry und Token Adapter auf die HTTP-Service-Schnittstelle. Für überprüfbare Downloads verwenden Sie ffcrate-transfer , die Stornierung mit dem Besitzer verknüpfen.

### Anforderungen, Validierung und Decodierung

Identifizieren Sie die Art und Weise, wie Sie Parameter, Header, JSON DTO und Statusverhalten kodieren.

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

Check 201, 401 und der angeschlagene Körper.

### Interceptor, Adapter und Löschung

Abbrechen der Anforderung und Schutz des Modells vor einem verspäteten Ereignis werden separat geprüft.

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

Öffnen Sie eine andere Bestellung zum Zeitpunkt der Aktualisierung des Tokens.

## Ergebnis prüfen

Schauen Sie sich 401/429-Codes, zwei parallele Aktualisierungsvorgänge, Fortschritt und veraltete Rückrufe an.

## Was FFCrate unterstützt

Interceptor- und Serialisierungsanforderungen bleiben die Anwendung API oder Apple Bundle.

[FFCrate-Dokumentation](/de/api/#ffcrate-http) · [Primärquelle](https://alamofire.github.io/Alamofire/)
