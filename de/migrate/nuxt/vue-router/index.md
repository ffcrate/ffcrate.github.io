# Vue Router FFCrate

Bibliothek · Kann umgezogen werden

4.715 Sterne GitHub · Vue Router 4 bei 2026-12-04. [Indikatorquelle](https://github.com/vuejs/router)

## API-Zuordnung

| Im Originalentwurf | Im FFCrate |
| --- | --- |
| `createRouter, path, useRoute` | `file_routes!, recognize` |
| `RouterView, beforeEach, KeepAlive` | `LayoutMatch, NavigationStack, guard` |

## Funktion portieren

Benannte Pfade, verschachtelte Steckdose und Parameter an die Routentabelle von FFCrate und Slot anhängen. Speichern Sie die Skripte von beforeEach als Check im Anwendungsrouter.

### Routen und Parameter

Speichern Sie die Spezifität der Routen, den Typparameter und die 404. Benannte Routen, ordnen Sie die Funktionen der Linkbildung an.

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

Vergleichen Sie statische und dynamische Pfadkreuzungen.

### RouterView, Guards und Back

Beschreiben Sie, welche Seite den Übergang durchläuft und welche Überprüfung den Login blockiert. KeepAlive drückt die Instanzdaten im Stack aus.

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

Streichen Sie den Eingang der Wache und überprüfen Sie die Geschichte.

[Referenz zum Beispiel](/de/libraries/routing/)

## Ergebnis prüfen

Überprüfen Sie den Basispfad, ändern Sie den Parameter für die gleiche Instanz, Schutz und Geschichte.

## Was FFCrate unterstützt

Download-Komponenten und Keep-alive Vue werden durch das Bildschirmidentitätsmanagement im NavigationStack ersetzt.

[FFCrate-Dokumentation](/de/libraries/routing/) · [Primärquelle](https://router.vuejs.org/guide/)
