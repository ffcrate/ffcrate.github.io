# Winkelrouter FFCrate

Bibliothek · Teilabdeckung

7.426.634 npm · @Winkel-/Router-Downloads für 2026-11-26 – 2026-12-02. [Indikatorquelle](https://api.npmjs.org/downloads/point/2026-11-26:2026-12-02/@angular/router)

## API-Zuordnung

| Im Originalentwurf | Im FFCrate |
| --- | --- |
| `Routes, :id, RouterOutlet` | `file_routes!, recognize, layout` |
| `canActivate, resolve, Router.navigate` | Explizite Verifizierung, Ressource, Transition |

## Funktion portieren

Verschieben Sie den Routenbaum, die Wächter, den Resolver und die Steckdose zu getippten Pfaden und window/stack.The Authorization Layer sollte die wiederhergestellte Route kennen und die Navigation beim Aktualisieren der Sitzung handhaben.

### Konfiguration und verschachtelte Steckdose

Segmente verschieben und Ordnung 404.Abfrageparameter als Teil der URL verarbeiten, Pfadparameter eingeben.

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

Öffnen Sie die angehängte URL direkt und überprüfen Sie das Layout.

### Guard, Resolver und Redirects

Speichern Sie die Berechtigungen und den obligatorischen Download, bis Sie fertig sind, und wenden Sie das Ergebnis nur auf die aktive Routeninstanz an.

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

Abbrechen des ausstehenden Übergangs und überprüfen, ob die vorherige Szene überlebt hat.

## Ergebnis prüfen

Überprüfen Sie canDeactivate auf Formular, verschachtelte URL, laden Sie auf SSR neu und leiten Sie nach dem Login um.

## Was FFCrate unterstützt

Auto-Boot Angular Route Module und DI Guards werden nicht in Rust durchgeführt.

[FFCrate-Dokumentation](/de/libraries/routing/) · [Primärquelle](https://angular.dev/guide/routing)
