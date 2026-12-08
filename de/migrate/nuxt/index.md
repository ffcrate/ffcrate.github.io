# Nuxt → FFCrate

Wähle eine Nuxt-Route und erhalte Rendering-Modus, Anfangsdaten und URL.

## API-Zuordnung

| Im Originalentwurf | Im FFCrate |
| --- | --- |
| `pages/[id].vue, NuxtLayout, useRoute` | `file_routes!, LayoutMatch, recognize` |
| `useAsyncData, refreshNuxtData` | Ressource, Reihenfolge der Anfragen |
| `server/api, runtimeConfig, routeRules` | HTTP API und Serverkonfiguration |
| `defineNuxtPlugin, useState, route middleware` | Dienstleistungen, Anwendungsbereich, Reiseroutenpolitik |
| `ClientOnly, payload, prerender` | DOM-Sitzung, Initialmodell, Fallback |

## Funktion portieren

Verschieben Sie einen Bildschirm zu den gleichen Eingabedaten.

### Seiten, Layouts und Parameter

Keep the public route and pass the matched id into the page. Both views render the same heading from that parameter.

```vue
<script setup lang="ts">
const route = useRoute();
</script>

<template>
  <h1>Order {{ route.params.id }}</h1>
</template>
```

`route_title.rs`

```rust
fn order_page(id: &str) -> ffcrate::Node {
    ffcrate::view! { <Heading level={1} text={format!("Order {id}")}/> }
}
```

**Änderungen überprüfen**

Open /orders/42 with the route registered. Verify the heading Order 42 and separately check the host's missing-route response.

### useAsyncData und relevante Daten

Bestimmen Sie die Schlüsselparameter, den Zeitpunkt der ersten Aufnahme und das Verhalten der wiederholten Anforderung und speichern Sie die Signatur der aktuellen Operation im Bildschirmmodell.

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

Ändern Sie die Einstellung, bevor die Anforderung abgeschlossen ist, und warten Sie dann auf beide Antworten.

### Nitro und Serverdaten

Lassen Sie die internen Umgebungsvariablen am Server, senden Sie die öffentliche Projektion an die Benutzeroberfläche. Geben Sie den Status, die Header und den Body jeder Route an.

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

Stellen Sie sicher, dass die 401 und die Redirect-Match und der öffentliche Build keine Servervariablen enthalten.

### Plugins, Status und Middleware

Übertragen Sie die Injektionen auf Rust-Dienste. Trennen Sie die Quelle des Zustands für die SSR. Führen Sie Sicherheitsüberprüfungen am richtigen Host und Server durch.

`services.rs`

```rust
use ffcrate::{Node, hooks::Scope, view};
use std::rc::Rc;

struct WorkspaceName(&'static str);

fn workspace(cx: &mut Scope<'_>) -> Node {
    let label = cx
        .use_service::<WorkspaceName>()
        .map_or("Personal", |name| name.0);
    view! { <Text text={label} /> }
}

fn project(cx: &mut Scope<'_>) -> Node {
    cx.provide_services(
        |services| services.insert(Rc::new(WorkspaceName("Design"))),
        |cx| cx.child("workspace", workspace),
    )
}
```

**Änderungen überprüfen**

Ersetzen Sie den API im Test und überprüfen Sie die verschiedenen Anmeldeinformationen.

[Referenz zum Beispiel](/de/libraries/hooks/#api)

### Hydratisierung und Vorabkörperung

Starten Sie die Clientfunktionen erst nach dem Einhängen.Prerendern Sie öffentliche URLs mit der gleichen Sprache und den gleichen Daten, die der Browser lesen wird.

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

Überprüfen Sie die gleichen Signaturen vor und nach Wasm und direkten Übergang, wenn das Netzwerk deaktiviert ist.

[Referenz zum Beispiel](/de/libraries/web/)

61.190 GitHub-Sterne bei 2026-12-04. [Indikatorquelle](https://github.com/nuxt/nuxt)

## Vergleich mit FFCrate

### HTML- und Dateiseiten

#### `Nuxt`

Nuxt verknüpft Seiten, Layouts und SSR-Ladungen in einem einzigen Vue-Ökosystem.

[Projektdokumentation](https://nuxt.com/docs)

#### FFCrate

FFCrate verbindet Rust-Routen mit Szene und generiert die gleiche Schnittstelle für native und Web. HTML-Export und Hydratation sind für das Web verfügbar.

[FFCrate-Dokumentation](/de/guides/web/)

### Übergang zwischen den Bildschirmen

#### `Nuxt`

Nuxt unterhält ein gemeinsames Layout und lädt Routendaten über seine Composables hoch.

[Projektdokumentation](https://nuxt.com/docs/4.x/getting-started/data-fetching)

#### FFCrate

FFCrate speichert einen Screenshot in NavigationStack und ermöglicht die Trennung zwischen einem sauberen Modell, einem Bootloader und einem einzelnen Host.

[FFCrate-Dokumentation](/de/libraries/routing/)

## Ursprüngliches Verhalten erfassen

Notieren Sie Seiten, Routenregeln, Nitro-Endpunkte, useAsyncData, Payload und Server-Weiterleitungen für eine einzelne Seite.

## Ansicht portieren

Abgleichen der Seiten mit dem FFCrate Datei-Router. Geben Sie HTML aus dem FFCrate SSR hostet den gleichen Ursprung und erstellt das gleiche Primärbild für das DOM/Wasm.

## Daten und Host

Entfernen Sie Nuxt Server/api zum alten HTTP-Dienst oder Vertrag, speichern Sie Caching und Header. Separate Browser- und Server-Zustand, Aktualisierung von Daten und Fehlerbehandlung.

## Beide Versionen vergleichen

Führen Sie Abfragen mit und ohne Cookies durch, vergleichen Sie den Pre-Render- und Client-Übergang, spielen Sie veraltete Nutzlast und TTL-Ablauf.

[Projektdokumentation](https://nuxt.com/docs)

## Bibliotheken und Werkzeuge

- [Tailwind CSS](/de/migrate/nuxt/tailwind/index.md)
- [Nuxt und Nitro](/de/migrate/nuxt/nuxt/index.md)
- [Vitest](/de/migrate/nuxt/vitest/index.md)
- [Pinia](/de/migrate/nuxt/pinia/index.md)
- [Vue Router](/de/migrate/nuxt/vue-router/index.md)
- [V. I18n](/de/migrate/nuxt/vue-i18n/index.md)
