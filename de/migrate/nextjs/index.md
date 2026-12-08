# Next.js → FFCrate

Portiere eine URL und halte fest, welche Daten vom Server kommen und welche Aktionen im Browser laufen.

## API-Zuordnung

| Im Originalentwurf | Im FFCrate |
| --- | --- |
| `app/page.tsx, [id], layout.tsx` | `file_routes!, recognize, render_layouts` |
| `Server / Client Components, hydration` | DOM Session, Server Image |
| `use server, route.ts, cookies` | HTTP Server Vertrag und UI Adapter |
| `fetch cache, revalidateTag, router.refresh` | explizite Cache- und Invalidierungsregeln |
| `output: export, middleware, redirects` | Export von FFCrate und HTTP-Routing |

## Funktion portieren

Verschieben Sie einen Bildschirm zu den gleichen Eingabedaten.

### Seitendateien, Dynamik und Layout

Keep the public route and pass the matched id into the page. Both views render the same heading from that parameter.

```tsx
export default async function OrderPage(
  { params }: { params: Promise<{ id: string }> },
) {
  const { id } = await params;
  return <h1>Order {id}</h1>;
}
```

`route_title.rs`

```rust
fn order_page(id: &str) -> ffcrate::Node {
    ffcrate::view! { <Heading level={1} text={format!("Order {id}")}/> }
}
```

**Änderungen überprüfen**

Open /orders/42 with the route registered. Verify the heading Order 42 and separately check the host's missing-route response.

### SSR, Kundengrenzen und Hydratation

Verschieben Sie die modellbasierte HTML-Konstruktion und geben Sie dem Client die gleichen öffentlichen Snapshot.Customer-Events, die nach dem Herunterladen von Wasm ausgeführt werden.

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

Vergleichen Sie Header und Daten vor JS und nach der Hydratation, einschließlich Abschirmung.

[Referenz zum Beispiel](/de/libraries/web/)

### Server Aktionen und Route Handler

Lassen Sie Servermutationen, Sitzung und Autorisierung auf dem Server, behandeln Sie den HTTP-Status und Anwendungsfehler und übertragen Sie das Bild sicher an SSR.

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

Check 401, 403, Konflikt aufzeichnen und Route wieder öffnen.

### Abrufen, Revalidieren und Relevanz

Halte fest, welche Schlüssel und Ereignisse Serverdaten und Browseransicht aktualisieren. Verwirf verspätete Antworten und invalidiere den Server-Cache explizit.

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

Aktualisieren Sie nach der Aufzeichnung nur die gewünschte Reihenfolge und testen Sie auf eine verspätete Antwort.

### Statik, SPA und Release

Separate statische Inhalte, Benutzerdaten und Proxies. Speichern Sie Weiterleitungen und Statuscodes, wo der Server sie bedient.

**Änderungen überprüfen**

Schalten Sie das Netzwerk nach Ihrem ersten Besuch aus und überprüfen Sie nur die vereinbarten öffentlichen Seiten.

[Referenz zum Beispiel](/de/libraries/web/)

143.948 GitHub-Sterne bei 2026-12-04. [Indikatorquelle](https://github.com/vercel/next.js)

## Vergleich mit FFCrate

### HTML und die Kundenszene

#### `Next.js`

Next.js kombiniert Server- und Clientkomponenten rund um Routen und Layouts App Router.

[Projektdokumentation](https://nextjs.org/docs/app/getting-started/server-and-client-components)

#### FFCrate

FFCrate verwendet eine Szene vom Typ Rust für Server-HTML und Client-DOM. Derselbe Bildschirm kann in einem nativen Host mit einem separaten HTTP-Adapter angehoben werden.

[FFCrate-Dokumentation](/de/guides/web/)

### Herstellung von Webartefakten

#### `Next.js`

Next.js unterstützt statischen Routenexport und proprietäre Montageregeln.

[Projektdokumentation](https://nextjs.org/docs/app/guides/static-exports)

#### FFCrate

FFCrate packt statische Routen, Wasm, Assets und Service Worker, und für ein einfaches Projekt können sie auf statischem Hosting gehostet werden.

[FFCrate-Dokumentation](/de/libraries/web/)

## Ursprüngliches Verhalten erfassen

Erfinden Sie App/Pages Router, RSC, Server Aktionen, Cookies, ISR und Middleware. Legen Sie Header und HTML für eine öffentliche URL fest.

## Ansicht portieren

Führen Sie die ausgewählte URL über den Server/Proxy auf die FFCrate-SSR-Seite aus. Bewegen Sie die freigegebenen Komponenten in Szene.Der Zustand des ersten Renderns wird durch denselben Vertrag erhalten, der Wasm unterstützt.

## Daten und Host

Lassen Sie Serveraktionen, Revalidierung, Sitzungsverarbeitung und API-Schlüssel in der Serverschicht, explizit Prefetch, statischen Export und personalisierte Datengrenzen.

## Beide Versionen vergleichen

Vergleichen Sie Status und Header, direkte URL ohne JS, Hydratation, Autorisierungsumleitung und Offline-Modus nur für öffentliche Ressourcen.

[Projektdokumentation](https://nextjs.org/docs/app/guides/migrating)

## Bibliotheken und Werkzeuge

- [Playwright](/de/migrate/nextjs/playwright/index.md)
- [Tailwind CSS](/de/migrate/nextjs/tailwind/index.md)
- [Reaktionsrouter](/de/migrate/nextjs/react-router/index.md)
- [TanStack Query](/de/migrate/nextjs/tanstack-query/index.md)
- [Zod](/de/migrate/nextjs/zod/index.md)
- [SWR](/de/migrate/nextjs/swr/index.md)
- [React Server Komponenten / Server Aktionen](/de/migrate/nextjs/server-components/index.md)
- [Vercel-Plattform](/de/migrate/nextjs/vercel/index.md)
