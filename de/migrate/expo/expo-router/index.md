# Expo Router → FFCrate

Bibliothek · Teilabdeckung

12.051.432 npm · Downloads von Expo-Routern für 2026-11-26 – 2026-12-02. [Indikatorquelle](https://api.npmjs.org/downloads/point/2026-11-26:2026-12-02/expo-router)

## API-Zuordnung

| Im Originalentwurf | Im FFCrate |
| --- | --- |
| `app, _layout.tsx, [id].tsx` | `file_routes!, LayoutMatch, recognize` |
| `router.push, router.replace, Tabs` | NavigationStack und Tab Modell |
| `Stack.Protected, Link, initialRouteName` | DeepLinks und Routenverifikation |

## Funktion portieren

Match App/s, genannt Layout, dynamische Segmente, Stacks und sichere Routen. Passen Sie externe URLs durch den registrierten Deep Link und Parameter durch den typisierten API.

### Dateien, Einstellungen und Layouts

Öffentliche Segmente und Layout speichern. Routengruppen, Standardseite und eingegebene ID stimmen explizit überein.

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

Eine direkte URL öffnet den gewünschten Inhalt und die Shell.

### Übergänge, Tabs und Returns

Wählen Sie, wann Sie einen neuen Datensatz erstellen und wann Sie den oberen ersetzen möchten. Jeder Tab hat seinen Stapelstatus.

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

Wenn Sie nach dem Ersetzen zurück sind, überprüfen Sie das Fehlen der vorherigen Seite.

[Referenz zum Beispiel](/de/libraries/routing/)

### Geschützte Routen und Dipllinks

Überprüfen Sie den Typ und Inhalt der externen URL.Behalten Sie die URL des Wartebildschirms bis zur Anmeldung und die API-Autorisierung auf dem Server.

`host_command.rs`

```rust
enum Command {
    OpenOrder(u64),
    Cancel,
}

fn decode(name: &str, payload: &str) -> Option<Command> {
    match name {
        "open-order" => Some(Command::OpenOrder(payload.parse().ok()?)),
        "cancel" if payload.is_empty() => Some(Command::Cancel),
        _ => None,
    }
}
```

**Änderungen überprüfen**

Wiederholen Sie den Kaltstart und kehren Sie aus dem geschlossenen Browser zurück.

## Ergebnis prüfen

Überprüfen Sie Linkweiterleitung, Routen innerhalb der Registerkarte, offenen Autorisierungsstart und SSR für eine öffentliche URL.

## Was FFCrate unterstützt

Es gibt primitive Routen. NativeTabs, Wächter und einige Layout-Designs variieren je nach API.

[FFCrate-Dokumentation](/de/libraries/routing/) · [Primärquelle](https://docs.expo.dev/router/introduction/)
