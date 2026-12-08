# Dioxus → FFCrate

Portiere eine RSX-Komponente zu JSX in Rust. Prüfe Signale, Routenzuordnung und Serverfunktionen getrennt.

## API-Zuordnung

| Im Originalentwurf | Im FFCrate |
| --- | --- |
| `rsx!, Element, Props` | `view!, Node` |
| `Signal, use_signal, use_future` | `use_state, Worklet, Resource` |
| `Routable, Navigator, Outlet` | `file_routes!, render_layouts, NavigationStack` |
| `#[server]` | `Services, Scene::view` |
| `WebView, desktop menus` | `WindowSpec, Scene, AccessibleRole` |

## Funktion portieren

Verschieben Sie einen Bildschirm zu den gleichen Eingabedaten.

### Von RSX zu JSX in Rust

Pass a title and an urgent flag. Both rows show the title and add Urgent only when the flag is true.

```rust
use dioxus::prelude::*;

#[component]
fn OrderRow(title: String, urgent: bool) -> Element {
    rsx! {
        div {
            span { "{title}" }
            if urgent { span { "Urgent" } }
        }
    }
}
```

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

Toggle the flag and keep the enclosing row identity unchanged.

### Signale, Effekte und Requests

Ändere `State` im Handler mit `HookEvent`. Starte Hintergrundarbeit aus dem Handler oder einem Mount-Effekt und leite das Ergebnis an den anfragenden Bildschirm zurück.

`use_state.rs`

```rust
use ffcrate::{Node, component, view};

#[component]
fn counter() -> Node {
    let count = use_state(|| 0_u32);
    let add = on_press(|event| {
        count.update(event, |value| value.saturating_add(1));
    });
    view! { <Button action={add} label={format!("Count {}", count.get())} /> }
}
```

**Änderungen überprüfen**

Löse mehrere Aktualisierungen schnell nacheinander aus. Verlasse den Bildschirm während eines Requests und prüfe, ob die Antwort keinen anderen Bildschirm verändert.

[Referenz zum Beispiel](/de/libraries/hooks/#api)

### Typisierte Routenparameter und Layouts

Behalte die vorhandenen Pfade. Gleiche die Route mit `recognize` ab und parse ihre Parameter in Rust-Typen, bevor du den Bildschirm auswählst. Bilde verschachtelte Layouts nach und speichere den Zustand pro Besuch im Stack.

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

Öffne eine Route mit gültiger ID und dann einen unbekannten Pfad. Geh zurück und prüfe das verschachtelte Layout und den Entwurf.

### Serverfunktionen und SSR

Belasse serverseitige Arbeit hinter einer HTTP-Schnittstelle. Gib der Szene einen Service mit Implementierungen für Server-Rendering, Browser-Requests und Tests.

`services.rs`

```rust
use ffcrate::{Node, hooks::Scope, view};
use std::rc::Rc;

struct WorkspaceName(&'static str);

fn workspace(cx: &mut Scope<'_>) -> Node {
    let label = cx
        .use_service::<WorkspaceName>()
        .map_or("Personal", |name| name.0);
    view! { <Text text={label} /> }
}

fn project(cx: &mut Scope<'_>) -> Node {
    cx.provide_services(
        |services| services.insert(Rc::new(WorkspaceName("Design"))),
        |cx| cx.child("workspace", workspace),
    )
}
```

**Änderungen überprüfen**

Vergleiche eine erfolgreiche Antwort und einen Serverfehler auf beiden Clients. Lade die Seite mit deaktiviertem Wasm und prüfe das anfängliche HTML.

[Referenz zum Beispiel](/de/libraries/hooks/#api)

### Desktopfenster und natives Rendering

Liste Bildschirme auf, die vom HTML oder CSS eines WebViews abhängen. Erstelle sie mit FFCrate-Ansichten neu. Konfiguriere das native Fenster mit `WindowSpec` und setze Barrierefreiheitsrollen an den Knoten.

`desktop.rs`

```rust
use ffcrate::{GlobalId, Node, WindowSpec, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let presented = use_state(|| false);
    let toggle = on_press(|e| presented.update(e, |value| !value));
    let spec = WindowSpec::new("Project inspector", "inspector", 520, 370).custom_chrome(true);

    let window = if *presented.get() {
        view! {
            <Dialog id={GlobalId::new(36)} title={spec.title} on_dismiss={toggle}>
                <Text text={format!("{} × {} · /{}", spec.width, spec.height, spec.route)}/>
            </Dialog>
        }
    } else {
        view! { <Spacer/> }
    };
    view! {
        <Column gap={9.0}>
            <Text text="Secondary window route: inspector" wrap={true}/>
            <Button key={toggle} action={toggle} label="Show window"/>
            {window}
        </Column>
    }
}
```

**Änderungen überprüfen**

Teste Größenänderung, Fokus und Anzeigeskalierung unter macOS und Windows.

[Referenz zum Beispiel](/de/libraries/desktop/)

40.016 GitHub Sterne bei 2026-12-04. [Indikatorquelle](https://github.com/DioxusLabs/dioxus)

## Vergleich mit FFCrate

### Rust-Markierung

#### `Dioxus`

Dioxus nutzt RSX für Komponentenbäume und Signale für reaktiven Zustand. Seine Full-Stack-Werkzeuge können Rust-Serverfunktionen bereitstellen.

[Projektdokumentation](https://dioxuslabs.com/learn/0.7/)

#### FFCrate

FFCrate baut mit JSX in view! Node-Werte. Scene bietet explizite Methoden für Ansicht und Update, ComponentScene startet eine Funktionskomponente mit Hooks.

[FFCrate-Dokumentation](/de/libraries/macros/)

### Natives Fenster

#### `Dioxus`

Dioxus Desktop erstellt Desktop-Benutzeroberfläche durch Web-Rendering in System WebView.

[Projektdokumentation](https://dioxuslabs.com/learn/0.7/guides/platforms/desktop/)

#### FFCrate

FFCrate fügt seinen nativen Canvas-Host, Fenster- und OS-Befehle hinzu. Der Browser DOM bleibt ein eigenständiger Host desselben Baumes.

[FFCrate-Dokumentation](/de/libraries/desktop/)

## Ursprüngliches Verhalten erfassen

Vergleichen Sie variable Signale, Read-on-Render, Coroutine, Dokument-APIs und Serverfunktionen. Erstellen Sie eine Dioxus-Router-Callmap.

## Ansicht portieren

Geben Sie den Status der Szene oder Hooks FFCrate an, um den Daten in einer verknüpften Liste Schlüssel zuzuweisen.

## Daten und Host

Separate Serverfunktionen vom Client API . Lassen Sie eine freigegebene Rust-Domäne. Konfigurieren Sie das Paket für den eigentlichen FFCrate-Host und überprüfen Sie die Systemmodule.

## Beide Versionen vergleichen

Überprüfen Sie die Dateiverschachtelung von Routen, die Speicherung des Fokus nach dem Verschieben des Knotens, den ersten SSR-Rahmen und die Anzahl der Remote-Aufrufe.

[Projektdokumentation](https://dioxuslabs.com/learn/0.7/)

## Bibliotheken und Werkzeuge

- [Tauri-Befehle / WebView](/de/migrate/dioxus/tauri/index.md)
- [Playwright](/de/migrate/dioxus/playwright/index.md)
- [wgpu](/de/migrate/dioxus/wgpu/index.md)
- [Dioxus-Fullstack](/de/migrate/dioxus/dioxus-fullstack/index.md)
- [Dioxus-Router](/de/migrate/dioxus/dioxus-router/index.md)
