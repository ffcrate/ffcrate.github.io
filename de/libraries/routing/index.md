# Navigation und Deep Links

Ordne Datei-Routen zu, behalte den Zustand beim Zurückgehen und öffne die App über einen Deep Link.

Plattformen — macOS · Windows · Web.

`NavigationStack` hält Entwurf, Fokus und Scrollposition pro Eintrag. Zurück öffnet den vorherigen Eintrag mit seinem Zustand.

Registriere auf dem Desktop ein URL-Schema, damit das System Deep Links in der App öffnet. Im Browser ordnet der Router Pfad und Parameter zu und verwaltet den Verlauf.

## Schnellstart

macOS oder Windows · aus der Wurzel des Reservators

```sh
cargo run --locked --offline -p ffcrate-gallery
```

Geben Sie in File Layouts einen Schildschirm ein, schalten Sie die Zeitschriften und wechseln Sie zwischen Summary und Details.

## JSX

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

## Verwendung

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

    stack.render(|_| {
        view! {
            <Column gap={8.0}>
                <Text text={page.route()}/>
                <Button key={action} action={action} label={caption}/>
            </Column>
        }
    })
}
```

## Rust API

### Datei Routen

- [`file_routes!`](/api/rust/ffcrate/macro.file_routes.html) - Formt Routen in der Montagephase.
- [`recognize`](/api/rust/ffcrate/routing/fn.recognize.html) Findet die Route und ihre dynamischen Parameter.
- [`Match::render_layouts`](/api/rust/ffcrate/routing/struct.Match.html#method.render_layouts) - Legt die Seite in den verschachtelten Slot ein.
- [`Match::dispatch_layouts`](/api/rust/ffcrate/routing/struct.Match.html#method.dispatch_layouts) - Überträgt die Aktion an die Handler der aktiven Shell.

### Ablauf und Übergang

- [`NavigationStack`](/api/rust/ffcrate/struct.NavigationStack.html) Speichert eine Sequenz von Instanzen von Bildschirmen im Modell.
- [`NavigationStack::render`](/api/rust/ffcrate/struct.NavigationStack.html#method.render) - Verknüpft die Leistung mit der aktuellen Stack-Aufzeichnung.
- [`Screen::key`](/api/rust/ffcrate/struct.Screen.html#method.key) Entfernt den Knotenschlüssel aus der Identität eines bestimmten Bildschirms.
- [`DeepLinks`](/api/rust/ffcrate/struct.DeepLinks.html) - Analyse des Links und Überprüfung der Registrierung des Antrags.

## Beschränkungen

- In Ihrem Browser funktionieren Übergänge in der Geschichte der Seite. Um aus dem Browser in die natürliche Anwendung zurückzukehren, registrieren Sie Ihr URL-Schema im OS-Paket.
