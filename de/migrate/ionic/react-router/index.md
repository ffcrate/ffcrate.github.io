# React Router → FFCrate

Bibliothek · Kann umgezogen werden

56.660 GitHub Sterne bei 2026-12-04. [Indikatorquelle](https://github.com/remix-run/react-router)

## API-Zuordnung

| Im Originalentwurf | Im FFCrate |
| --- | --- |
| `createBrowserRouter, useParams, path params` | `file_routes!, recognize, Match::param` |
| `Outlet, index route, useOutletContext` | `_layout.rs, LayoutMatch, Context` |
| `loader, action, redirect, errorElement` | Streckenvertrag, Ergebnis, Aussetzung |
| `Link, useNavigate, replace, back` | Link, NavigationStack, System History |

## Funktion portieren

Behalte URL, Pfad- und Query-Parameter in der Routentabelle. Lade Daten über einen Dienst und halte den Ladezustand je Bildschirm in der Szene.

### Route, Params und nicht gefunden

Legen Sie den Pfad /orders/:id/ aus der Datei orders/[id].rs fest und prüfen Sie, ob der Parameter vor dem Herunterladen konvertiert wird.

```tsx
import { createBrowserRouter, useParams } from "react-router";

function Order() {
  const { id } = useParams();
  return <h1>Order {id}</h1>;
}

export const router = createBrowserRouter([
  { path: "/", element: <h1>Orders</h1> },
  { path: "/orders/:id", element: <Order /> },
  { path: "*", element: <h1>Page not found</h1> },
]);
```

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

Öffnen /orders/1042/, /orders/no-id/ und random path.

### Eingebettetes Layout und Zustand

Legen Sie den gemeinsamen Titel und Kontext in das Layout des Zweigs ein. Erstellen Sie den Indexzweig separat. Der Kontext für die Kind-Szene sollte beim Senden angegeben werden.

`context.rs`

```rust
use ffcrate::{
    Node, component,
    hooks::{Context, Scope},
    view,
};

static WORKSPACE: Context<&'static str> = Context::new("example.workspace", || "Unassigned");

#[component]
fn badge(cx: &mut Scope<'_>) -> Node {
    let workspace = use_context(&WORKSPACE);
    view! { <Text text={*workspace} /> }
}

#[component]
fn page(cx: &mut Scope<'_>) -> Node {
    let personal = use_state(|| false);
    let switch = on_press(|event| personal.update(event, |value| !value));
    let workspace = if *personal.get() { "Personal" } else { "Team" };
    let badge = cx.provide_context(&WORKSPACE, workspace, |cx| cx.child("badge", badge));
    view! {
        <View class="gap-2">
            {badge}
            <Button action={switch} label="Switch workspace" />
        </View>
    }
}
```

**Änderungen überprüfen**

Gehen Sie zwischen den Kind-Seiten und überprüfen Sie den allgemeinen Entwurf.

[Referenz zum Beispiel](/de/libraries/hooks/#api)

### Loader, Action und Redirection

Verschieben Sie den Download auf Widget bereit und senden Sie die Aktion separat. HTTP redirect state return vom Webhost.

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

Überprüfen Sie den Downloadfehler, die erfolgreiche Übermittlung und die URL-Änderung nach 303.

### Link, Transitions und Back

Das Web benötigt eine Adresse und einen Browser zurück, und das native benötigt einen Kopierschlüssel.

`navigation_stack.rs`

```rust
use ffcrate::{NavigationStack, Node, component, hooks::Scope, view};

#[component]
fn navigation_stack(cx: &mut Scope<'_>) -> Node {
    let window = cx.window();
    let root = knob(cx, "navigation-stack", "start").to_owned();
    let stack_name = format!("storybook-nav:{root}");
    let next = on_press(|e| {
        NavigationStack::load(e.model, window, &stack_name, &root).push(e.model, "details");
    });
    let previous = on_press(|e| {
        NavigationStack::load(e.model, window, &stack_name, &root).pop(e.model);
    });
    let stack = NavigationStack::load(cx.model(), window, &stack_name, &root);
    stack.render(|screen| {
        if stack.can_pop() {
            view! {
                <Column gap={10.0}>
                    <Text text="Project Atlas"/>
                    <Button key={previous} action={previous} label="Back to"/>
                </Column>
            }
        } else {
            view! {
                <Column gap={10.0}>
                    <Text text={screen.route()}/>
                    <Input key={screen.key(1)} placeholder="Black before the passage"/>
                    <Button key={next} action={next} label="Opening details"/>
                </Column>
            }
        }
    })
}
```

**Änderungen überprüfen**

Nach dem Ersetzen sollte es keinen Zwischenbildschirm in der Story geben.

[Referenz zum Beispiel](/de/components/navigation-stack/)

## Ergebnis prüfen

Öffne die verschachtelte URL direkt. Prüfe Weiterleitung, Zurück und Hydration nach einem Neuladen.

## Was FFCrate unterstützt

Datei-Routen und NavigationStack decken Routenzuordnung und Besuchszustand ab. Portiere Loader und Actions in die Daten- und Serverschicht.

[FFCrate-Dokumentation](/de/libraries/routing/) · [Primärquelle](https://reactrouter.com/start/modes)
