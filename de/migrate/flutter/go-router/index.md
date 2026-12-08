# go_router → FFCrate

Bibliothek · Teilabdeckung

## API-Zuordnung

| Im Originalentwurf | Im FFCrate |
| --- | --- |
| `GoRoute, goNamed, pathParameters` | `file_routes!, Match::param` |
| `ShellRoute, StatefulShellRoute, redirect` | LayoutMatch, Stapel auf Tab, Guard |

## Funktion portieren

Match GoRoute/ShellRoute/redirect, path and query with route files nested by UI and auth gate. Check two independent stacks for tab-shell.

### Trassen und Parameter

Speichern Sie die URL und benannte Übergänge als Adressaufbaufunktionen. Deaktivieren Sie die Einstellung und überprüfen Sie vor der Anforderung.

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

Vergleichen Sie direkte Eingabe und falsche Bestell-ID.

### Shell, Redirect und Conservation

Beschreiben Sie, welcher Stapel für jeden Shell-Zweig gespeichert wird, und wenden Sie die Autorisierungsregel vor dem direkten Link an.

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

Schalten Sie die Registerkarten, überprüfen Sie die Weiterleitung und zurück.

[Referenz zum Beispiel](/de/libraries/routing/)

## Ergebnis prüfen

Vergleichen Sie direkte URL, zurück, speichern Sie den Tab-Stack und verschieben Sie den Deep Link nach dem Login.

## Was FFCrate unterstützt

Eingebettete Schalenzweige und deren Restaurierung sollten explizit ausgedrückt werden.

[FFCrate-Dokumentation](/de/libraries/routing/) · [Primärquelle](https://pub.dev/packages/go_router)
