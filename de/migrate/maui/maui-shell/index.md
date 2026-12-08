# .NET MAUI Shell → FFCrate

APIs und Standards · Teilabdeckung

## API-Zuordnung

| Im Originalentwurf | Im FFCrate |
| --- | --- |
| `GoToAsync, Routing.RegisterRoute, QueryProperty` | file_routes!, Recogniz und DTO |
| `ShellItem, ShellSection, PopAsync` | NavigationStack zum Bereich |

## Funktion portieren

URIs, Routenhierarchie, Flyout und Registerkarten mit FFCrate-Tasten anpassen. Bewegen Sie eine Route zu einem vorhandenen Host und halten Sie den Rest der Gruppen in separaten Stapeln.

### Routen und Abfrage

Stellen Sie die genaue URL und die vereinbarte Parametertasche mit Typprüfung wieder her.Übertragen Sie keine Shell-Objekte an Rust ABI.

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

Überprüfen Sie den direkten Eintrag mit gültigen und ungültigen Parametern.

### Tabs, Stapel und Retouren

Verteilen Sie die Registerkartenstapel entsprechend dem Zustand, bestimmen Sie die Rückgabebefehle für jede Tiefe und jeden zeitlichen Dialog.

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

Ändern Sie den Tab und gehen Sie zurück zur vorherigen Position.

[Referenz zum Beispiel](/de/libraries/routing/)

## Ergebnis prüfen

Überprüfen Sie den Stack, den aufgeschobenen Link, die Tab-Wiederherstellung und die Abonnement-Order.

## Was FFCrate unterstützt

FFCrate erstellt keine native .NET MAUI Shell. Implementieren Sie die Panelvorlage in Node.

[FFCrate-Dokumentation](/de/libraries/routing/) · [Primärquelle](https://learn.microsoft.com/en-us/dotnet/maui/fundamentals/shell/)
