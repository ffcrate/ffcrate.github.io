# SolidJS FFCrate

Übertrage Signale und berechnete Werte in Szenenzustand. Prüfe, welche Änderungen jede Ansicht betreffen.

## API-Zuordnung

| Im Originalentwurf | Im FFCrate |
| --- | --- |
| `createSignal, createMemo` | `use_state, use_memo` |
| `Show, For, Index, props` | view!, Rust match und stabile Tasten |
| `createEffect, onCleanup, createRoot` | Umfang: : use_effect und Bereinigung |
| `createResource, Suspense, ErrorBoundary` | Resource<Result<T, E>>, Suspense в view! |
| `Solid Router, useParams, useNavigate` | `file_routes!, recognize, NavigationStack` |

## Funktion portieren

Verschieben Sie einen Bildschirm zu den gleichen Eingabedaten.

### Signale, Memo und Tracking

Store the search input. Both views filter the same three items using a trimmed, case-insensitive query.

```tsx
import { createMemo, createSignal } from "solid-js";

export function Materials() {
  const [query, setQuery] = createSignal("");
  const items = ["Paper", "Ink", "Cardboard"];
  const matches = createMemo(() =>
    items.filter(item => item.toLowerCase().includes(query().trim().toLowerCase())));
  return <>
    <label>Search materials <input value={query()} onInput={e => setQuery(e.currentTarget.value)} /></label>
    <p>{matches().join(", ")}</p>
  </>;
}
```

`materials.rs`

```rust
use ffcrate::{ActionKind, Node, component, hooks::Scope, view};

#[component]
fn materials(cx: &mut Scope<'_>) -> Node {
    let query = use_state(String::new);
    let edit = on(ActionKind::Change, |e| query.set(e, e.action.value.clone()));
    let filter = query.get().trim().to_lowercase();
    let found = ["Paper", "Ink", "Cardboard"]
        .into_iter()
        .filter(|item| item.to_lowercase().contains(&filter))
        .collect::<Vec<_>>()
        .join(", ");
    view! {
        <View>
            <Field action={edit} label="Search materials" value={query.get()}/>
            <Text text={found}/>
        </View>
    }
}
```

**Änderungen überprüfen**

Type PA, then clear the field. Check the same matching items in both versions.

### Show, For und JSX

Trennen Sie die Bindung an den Datensatz von der Bindung an den Index. Beim Sortieren geht der Knoten nach der Aufzeichnung, weil der Schlüssel aus dem Modell genommen wird.

`composition.rs`

```rust
use ffcrate::{Node, view};

fn order_row(title: &str, urgent: bool) -> Node {
    view! {
        <Row class="items-center gap-2">
            <Text text={title}/>
            {if urgent { <Text text="Urgent"/> }}
        </Row>
    }
}
```

**Änderungen überprüfen**

Überprüfen Sie die Sortierung mit offener Bearbeitung.

### Effekte, Wurzel-Skala und Reinigung

Machen Sie die Abhängigkeiten explizit, registrieren Sie den Effekt nach dem Commit und verknüpfen Sie die Lebensdauer der Ressource mit der Instanz.

`use_effect.rs`

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn editor(cx: &mut Scope<'_>) -> Node {
    let field = use_element_ref();
    use_effect((), move |commands| {
        field.focus(commands);
        None
    });
    view! { <Input reference={field} placeholder="Draft" /> }
}
```

**Änderungen überprüfen**

Beim Demontieren und Wiedereingeben wird die Ressource genau einmal geöffnet.

[Referenz zum Beispiel](/de/libraries/hooks/#api)

### Ressource, Spannung und Fehler

Завершайте ресурс через Resolve. Укажите fallback в Suspense и прочитайте результат в дочернем узле.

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

Überprüfen Sie die wartende, bereite und falsche Antwort auf einer Seite.

### Navigation und Parameter

Speichern Sie jede externe Adresse und Suchparameterwerte.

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

Klicken Sie auf den Link, kopieren Sie die URL und öffnen Sie auf einem leeren Tab.

37.084 GitHub Sterne bei 2026-12-04. [Indikatorquelle](https://github.com/solidjs/solid)

## Vergleich mit FFCrate

### Zeichnungen und Berechnungen

#### `SolidJS`

Solid bindet Effekte an das Lesen von Signalen, indem es Updates feinkörnig verfolgt.

[Projektdokumentation](https://docs.solidjs.com/concepts/intro-to-reactivity)

#### FFCrate

Mit FFCrate können Sie ein Bild eingeben und den externen Zustand abonnieren, und die Berechnungen in Memo behalten. Der Widget-Vertrag bleibt unverändert, wenn Sie vom DOM zum nativen Host wechseln.

[FFCrate-Dokumentation](/de/libraries/hooks/)

### Verzögerter Inhalt

#### `SolidJS`

Solid nutzt Ressourcen und Suspense für asynchron geladene Teile des Baumes.

[Projektdokumentation](https://docs.solidjs.com/reference/components/suspense)

#### FFCrate

In FFCrate akzeptiert Suspense getippte Ressource und Suspension. Sie können das Warten aus der üblichen Rust-Logik der Szene erstellen und auflösen.

[FFCrate-Dokumentation](/de/libraries/hooks/)

## Ursprüngliches Verhalten erfassen

Separate Browsereffekte und DOM-Zugriffe aus Daten.

## Ansicht portieren

Implementieren Sie die Komponenten mit view!. Platzieren Sie ComponentScene-Grenzen um unabhängig aktualisierte Abschnitte und verwenden Sie explizite Listenschlüssel.

## Daten und Host

Benennen Sie die Fast-Loader-Zustände und übergeben Sie den typisierten Suspense-Token.Geben Sie den Leads ein Maß für die Anzahl der Renderings, da die feinkörnige Strategie unterschiedlich ist.

## Beide Versionen vergleichen

Reproduzieren Sie eine schnelle Änderung des Ressourcenparameters, Stornierung, Fallback und verschachtelte Grenzen Fehler.

[Projektdokumentation](https://docs.solidjs.com/concepts/intro-to-reactivity)

## Bibliotheken und Werkzeuge

- [Tailwind CSS](/de/migrate/solidjs/tailwind/index.md)
- [Vit](/de/migrate/solidjs/vite/index.md)
- [TanStack Query](/de/migrate/solidjs/tanstack-query/index.md)
- [TanStack Virtual](/de/migrate/solidjs/tanstack-virtual/index.md)
- [Feste Primitiven](/de/migrate/solidjs/solid-primitives/index.md)
- [Fester Router](/de/migrate/solidjs/solid-router/index.md)
