# Dioxus Fullstack - FFCrate

APIs und Standards benötigen einen Adapter

## API-Zuordnung

| Im Originalentwurf | Im FFCrate |
| --- | --- |
| `#[server], server context, fullstack` | Typisierter HTTP-Port und Server |
| `SSR, hydration, server_cached` | DOM SSR und Initial Model |

## Funktion portieren

Server Rust-Funktionen separat lassen, sie über die übliche URL und DTO exportieren. SSR FFCrate mit der gleichen Nutzlast sammeln, Build- und Clientstatus-Compliance überprüfen.

### Serverfunktionen und auth

Verschieben Sie die URL und den Body-Vertrag, speichern Sie Autorisierung und Statusverarbeitung. Eine Schnittstelle ermöglicht es Ihnen, verschiedene Adapter aus dem SSR und dem Client zu verwenden.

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

Überprüfen Sie das Fehlen einer Sitzung und die Nichtverfügbarkeit des Servers.

### HTML, Hydratation und Daten

Wählen Sie einen öffentlichen ersten Snapshot und stabile Schlüssel, Cache auf dem Server, begrenzen Sie den Abfragebereich oder sichern Sie freigegebene Inhalte.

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

Vergleichen Sie HTML, Hydratation und zwei verschiedene Sitzungen.

[Referenz zum Beispiel](/de/libraries/web/)

## Ergebnis prüfen

Überprüfen Sie Cookies und 401, Reconnection, direkte URL-Öffnung und Hydratationsfehlanpassung.

## Was FFCrate unterstützt

Der server_fn-Mechanismus, die automatische Serialisierung und die Dioxus-Server-Hooks werden nicht importiert.

[FFCrate-Dokumentation](/de/guides/web/) · [Primärquelle](https://dioxuslabs.com/learn/0.7/essentials/fullstack/)
