# React Server Components / Server Aktionen → FFCrate

APIs und Standards · Sie müssen hinzufügen

## API-Zuordnung

| Im Originalentwurf | Im FFCrate |
| --- | --- |
| `Server Component, use client` | `DOM SSR, Model, hydration` |
| `Server Action, use server, revalidatePath` | Dokumentierter Endpunkt und Ergebnis |

## Funktion portieren

Trennen Sie den RSC-Stream, die Revalidierungs-Tags und Mutationen von der Benutzeroberfläche. Speichern Sie Server-Aktionen auf dem alten Server API . Bewegen Sie die Seite in einen deterministischen Zustand SSR für Wasm .

### Der Serverbaum und die Clientinsel

Übertragen Sie das Modell in HTML an die Öffentlichkeit. Client-Ereignisse gehören nach Hydratation zu Wasm, Server-Code bleibt Server-Code.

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

Vergleichen Sie HTML ohne JS mit den ersten Werten nach Wasm Start.

[Referenz zum Beispiel](/de/libraries/web/)

### Mutationen und Servergrenzen

Lassen Sie die Autorisierung und Mutation am Server, geben Sie dem Browser nur den zulässigen Vertrag.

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

Senden Sie die Aufzeichnung ohne Sitzung und wiederholen Sie sie dann mit der aktuellen.

## Ergebnis prüfen

Überprüfen Sie das Identitätscookie, CSRF, den Status der fehlgeschlagenen Aktion und HTML/Client auf derselben Eingabe.

## Was FFCrate unterstützt

FFCrate SSR bietet HTML und versteht nicht React Flight, Server Actions Wire Protocol oder ISR.

[FFCrate-Dokumentation](/de/guides/web/) · [Primärquelle](https://nextjs.org/docs/app/getting-started/server-and-client-components)
