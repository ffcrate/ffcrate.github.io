# SvelteKit → FFCrate

Rahmenbedingungen · Teilbereich

20.936 GitHub Sterne bei 2026-12-04. [Indikatorquelle](https://github.com/sveltejs/kit)

## API-Zuordnung

| Im Originalentwurf | Im FFCrate |
| --- | --- |
| `+page, +layout, +error` | file_routes!, erkennen und Fallback |
| `load, +page.server, actions` | HTTP-Vertrag, Ressource und Client-Bild |

## Funktion portieren

Entfernen Sie +layout/+page, laden Sie, Aktionen und Prerender. Seiten verschieben sich nach URL, bilden Aktionen zur Servergrenze, Layout-Status zum einzelnen Szenenbesitzer.

### Dateien, Layout und Fehler

Speichern Sie die Einstellungen und den Inhalt des allgemeinen Layouts. Weisen Sie dem Server den korrekten HTTP-Status und den Inhalt des Fehlers zu.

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

Öffnen Sie einen direkten Link mit einem gültigen und ungültigen Parameter.

### Last, Form Aktionen und SSR

Verschieben Sie den SSR-Download und den Formularhandler unabhängig voneinander.

`suspense.rs`

```rust
use ffcrate::{Node, Resource, component, view};

#[component]
fn order(resource: &Resource<Result<String, String>>) -> Node {
    view! {
        <Suspense fallback={<Text>Loading order...</Text>}>
            {order_result(resource.read()?.as_ref())}
        </Suspense>
    }
}

fn order_result(result: &Result<String, String>) -> Node {
    result.as_ref().map_or_else(
        |error| view! { <Text class="text-danger">{error}</Text> },
        |title| view! { <Heading level={1}>{title}</Heading> },
    )
}
```

**Änderungen überprüfen**

Überprüfen Sie das Formular ohne JS und nach dem Herunterladen von Wasm, ob es Teil des Produkts ist.

## Ergebnis prüfen

Vergleichen Sie Submit ohne JS und in SPA, Validierungsfehler, Redirect-Status und Retouren.

## Was FFCrate unterstützt

SvelteKit Load und Server-Action Verarbeitung können nicht automatisch ersetzt werden.

[FFCrate-Dokumentation](/de/guides/web/) · [Primärquelle](https://svelte.dev/docs/kit/introduction)
