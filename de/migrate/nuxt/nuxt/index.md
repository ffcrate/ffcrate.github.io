# Nuxt und Nitro: FFCrate

Rahmenbedingungen · Teilbereich

61.190 GitHub · Nuxt Sterne bei 2026-12-04. [Indikatorquelle](https://github.com/nuxt/nuxt)

## API-Zuordnung

| Im Originalentwurf | Im FFCrate |
| --- | --- |
| `pages, layouts, route middleware` | file_routes!, LayoutMatch und Zugriffsüberprüfung |
| `server/api, useFetch, runtimeConfig` | HTTP Service und SSR Daten |

## Funktion portieren

Separate Seiten/Layouts, Middleware, Serverrouten und Payload. Verschieben Sie den Browserbaum separat. Nitro HTTP und Serverrouten können hinter einem stabilen API gespeichert werden.

### Seiten, Layouts und Middleware

Kombinieren Sie dynamische Segmente und Fallback-Layout Navigieren und autorisieren Sie die Anforderung an ihren ursprünglichen Grenzen.

`route_params.rs`

```rust
use ffcrate::{Node, View, file_routes, routing, view};

// index.rs exports PAGE = "orders"; orders/[id].rs exports PAGE = "order".
file_routes!("examples/migration_routes", ROUTES, &'static str);

fn screen(view: &View) -> Node {
    let title = match routing::recognize(ROUTES, &view.route) {
        Some(route) => match route
            .param("id")
            .and_then(|id| id.parse::<u64>().ok())
            .filter(|id| *id > 0)
        {
            Some(id) => format!("Order {id}"),
            None if route.route.page == "orders" => "Orders".to_owned(),
            None => "Order not found".to_owned(),
        },
        None => "Page not found".to_owned(),
    };
    view! { <Heading level={1} text={title} /> }
}
```

**Änderungen überprüfen**

Überprüfen Sie die direkte Anmeldung ohne Sitzung und laden Sie sie nach der Autorisierung neu.

### Nitro, Beladung und allgemeine Typen

Speichern Sie Nitro, solange Sie seine Verbraucher haben. Geben Sie dem Kunden nur eine öffentliche Konfiguration und eine vereinbarte Statusantwort.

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

Vergleichen Sie SSR-Status, Körper und leiten Sie auf den alten und neuen Pfaden um.

## Ergebnis prüfen

Vergleichen Sie die Antwort ohne JS, SEO, Redirect, TTL, Front-End-Historie und Pre-Render für dynamische Pfade.

## Was FFCrate unterstützt

FFCrate SSR und statischer Export sind verfügbar, Nitro Middleware und der Status des automatischen Serialisierungsservers sind nicht substituiert.

[FFCrate-Dokumentation](/de/guides/web/) · [Primärquelle](https://nuxt.com/docs)
