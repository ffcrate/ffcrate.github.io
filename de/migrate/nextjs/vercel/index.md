# Vercel-Plattform: FFCrate

Service · Benötigt einen Adapter

## API-Zuordnung

| Im Originalentwurf | Im FFCrate |
| --- | --- |
| `vercel.json, rewrites, output` | Statische Exporte und HTTP-Regeln |
| `Serverless Functions, Edge, env` | Server-Endpunkt und Konfiguration |

## Funktion portieren

Identifizieren Sie Edge/Node Runtime, Header, Redirects und Pfade von öffentlichen Assets. Statischer Export kann auf statischem Hosting gehostet werden, SSR läuft mit Ihrem Dienst mit der gleichen URL.

### Hosting, Statik und Redirects

Speichern Sie den kanonischen Pfad und schreiben Sie den SSR-Handlerplatz neu, an dem der Anwendungshost ausgeführt werden kann.

`web.rs`

```rust
use ffcrate::{ActionKind, ColorRole, Node, component, hooks::Scope, view, web::Dom};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let title = use_state(|| String::from("Design & review"));
    let change = on(ActionKind::Change, |e| {
        title.set(e, e.action.value.clone())
    });

    let page = view! { <Heading level={2} text={title.get().as_str()}/> };
    let html = Dom::new(&page).html();
    view! {
        <Column gap={10.0}>
            <Field key={change} action={change} label="Heading" value={title.get().as_str()}/>
            {page}
            <Text wrap={true} text={html} color_role={ColorRole::Secondary}/>
        </Column>
    }
}
```

**Änderungen überprüfen**

Öffne einen tiefen Pfad ohne vorherigen Übergang.

[Referenz zum Beispiel](/de/libraries/web/)

### Server-Funktionen und Geheimnisse

Lassen Sie die Server-only-Konfiguration in der Laufzeit und überprüfen Sie das API-Routing unabhängig von der Benutzeroberfläche.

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

Überprüfen Sie die kalte Anfrage und stellen Sie sicher, dass es keine Geheimnisse im Kundenexport gibt.

## Ergebnis prüfen

Überprüfen Sie auf Fallback-Umschreiben, korrekten Inhaltstyp WASM, Cache-Kontrolle, Netzwerktrennung und direkte Links.

## Was FFCrate unterstützt

Vercel-spezifische SSR/Edge-Laufzeit API und ISR bleiben im bestehenden Backend.

[FFCrate-Dokumentation](/de/guides/web/) · [Primärquelle](https://vercel.com/docs)
