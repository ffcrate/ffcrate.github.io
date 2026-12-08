# Dioxus Router FFCrate

Bibliothek · Teilabdeckung

## API-Zuordnung

| Im Originalentwurf | Im FFCrate |
| --- | --- |
| `Routable, Route, Layout` | file_routes!, erkennen und typisieren Parameter |
| `Link, use_navigator, navigation history` | `Link, NavigationStack, deep links` |

## Funktion portieren

Kombinieren Sie Routable Enum, Outlet und use_navigator mit Route-Dateien, typisierten Argumenten und NavigationStack.

### Typen, enum und verschachtelte Routen

Speichern Sie die URL-Form und Routenzuordnung, verlassen Sie sich nicht auf Makrokompatibilität. Verschieben Sie verschachtelte Layouts über Zweige hinweg.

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

Check 404, Prozent-kodierte Parameter und verschachteltes Segment.

### Link und Navigator

Vergleichen Sie Stack/Fenster-Scoping, Browser-Back und Adressleiste. Geben Sie jeder Instanz einen eigenen Schlüssel.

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

Überprüfen Sie Push, Ersetzen und Wiederherstellen des vorherigen Datensatzes.

[Referenz zum Beispiel](/de/libraries/routing/)

## Ergebnis prüfen

Überprüfen Sie das Nesting-Layout, die Rückseite, den Interop-Deep-Link und die Speichereinstellungen.

## Was FFCrate unterstützt

Dioxus Routing Tree und Makro sind nicht direkt mit FFCrate kompatibel.

[FFCrate-Dokumentation](/de/libraries/routing/) · [Primärquelle](https://dioxuslabs.com/learn/0.7/essentials/router/)
