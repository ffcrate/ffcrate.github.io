# AndroidX Navigation FFCrate

Bibliothek · Teilabdeckung

## API-Zuordnung

| Im Originalentwurf | Im FFCrate |
| --- | --- |
| `NavHost, composable(), navArgument` | file_routes!, Routen- und Typprüfung |
| `popBackStack, SavedStateHandle` | NavigationStack und Refurbished Modell |

## Funktion portieren

Schreibe Graphziele, Argumente, gespeicherten Zustandshandle und System zurück zu Routen und NavigationStack. Speichern Sie App Link Filter und Identifikatoren für den Kaltstart.

### NavGraph und Route Argumente

Teilen Sie die Konfiguration des Graphen in Dateirouten, Layout und explizites Lesen des Parameters.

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

Überprüfen Sie die obligatorische Einstellung und 404.

### SavedStateHandle und Android Back

Übertragen Sie den Aufzeichnungszustand an seinen Instanzschlüssel. Speichern Sie die Hardware-Taste und die Systemaktivierungsverarbeitung separat.

`routing.rs`

```rust
use ffcrate::{NavigationStack, Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let window = cx.window();
    let open = on_press(|e| {
        NavigationStack::load(e.model, window, "orders", "/orders/").push(e.model, "/orders/42/");
    });
    let back = on_press(|e| {
        NavigationStack::load(e.model, window, "orders", "/orders/").pop(e.model);
    });
    let stack = NavigationStack::load(cx.model(), window, "orders", "/orders/");
    let detail = stack.can_pop();
    let page = stack.current();
    let (action, caption) = if detail {
        (back, "Back to")
    } else {
        (open, "Open Project Atlas")
    };

    stack.render(|screen| {
        let input = if detail {
            view! { <Spacer/> }
        } else {
            view! { <Input key={screen.key(1)} placeholder="List draft"/> }
        };
        view! {
            <Column gap={8.0}>
                <Text text={page.route()}/>{input}
                <Button key={action} action={action} label={caption}/>
            </Column>
        }
    })
}
```

**Änderungen überprüfen**

Überprüfen Sie nach dem Neustart mit dem wiederhergestellten Bildschirm.

[Referenz zum Beispiel](/de/libraries/routing/)

## Ergebnis prüfen

Starten Sie den Neustart, tiefe Verbindung zum verschachtelten Bildschirm und Systemrückseite mit einer offenen Tastatur.

## Was FFCrate unterstützt

Predictive Back und automatische Serialisierung von saveStateHandle erfordern eine Verifizierung und einen Adapter.

[FFCrate-Dokumentation](/de/libraries/routing/) · [Primärquelle](https://developer.android.com/guide/navigation)
