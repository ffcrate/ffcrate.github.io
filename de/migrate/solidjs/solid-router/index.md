# Solider Router → FFCrate

Bibliothek · Teilabdeckung

1.333 GitHub-Sterne bei 2026-12-04. [Indikatorquelle](https://github.com/solidjs/solid-router)

## API-Zuordnung

| Im Originalentwurf | Im FFCrate |
| --- | --- |
| `Router, Route, useParams` | file_routes!, LayoutMatch und Match:::param |
| `useNavigate, query, action` | Ressource, Transition und HTTP-Vertrag |

## Funktion portieren

Vergleichen Sie URL-Muster, Parameter und Daten-Hooks. Laden Sie die Daten separat vom Baumgebäude herunter und beheben Sie die abhängigen Anforderungen bei der Änderung des Routenschlüssels.

### Route, Eckpunkte und Anordnung

Speichern Sie dynamische Segmente und Fallback. Erstellen Sie ein generisches Layout, das von Seiten getrennt ist, die einen gespeicherten Entwurf benötigen.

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

Öffnen Sie die URL direkt und ändern Sie dann die Child-Route.

### Abfrage- und Navigationstätigkeiten

Überprüfen Sie das aktuelle Ergebnis der Quelle mit dem Route-Schlüssel. Sie können die alte Anforderung abbrechen, aber die Benutzeroberfläche überprüft immer noch die ID.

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

Zurück zum Zeitpunkt des Ladens.

## Ergebnis prüfen

Überprüfen Sie den verschachtelten Übergang mit der Option, stornieren Sie den vorherigen Download und direkten SSR.

## Was FFCrate unterstützt

Feinkörnige Ressourcen-Tracking und Preloading Solid Router haben ihre eigene Semantik.

[FFCrate-Dokumentation](/de/libraries/routing/) · [Primärquelle](https://docs.solidjs.com/solid-router)
