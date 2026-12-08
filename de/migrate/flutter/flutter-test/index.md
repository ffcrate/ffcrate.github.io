# flutter_test / integration_test → FFCrate

Werkzeug · Teilbeschichtung

## API-Zuordnung

| Im Originalentwurf | Im FFCrate |
| --- | --- |
| `WidgetTester, pump, tap, find` | FFCrate Harness, Tick, Tap und Semantik |
| `integration_test, golden, Semantics` | Storybook, Testkit und Real Hosts |

## Funktion portieren

Die Szene und die Semantik in Testkit sammeln, die expliziten Tick-Zeit- und Zustands-/Route-Tests bestimmen, Systemoberflächen, Tastatur und Benachrichtigungen auf Simulatoren oder Geräten überprüfen.

### Pumpen und Anfassen

Erstellen Sie eine Szene mit einem Fixpunkt und einer festen Zeit. Suchen Sie nach dem Element nach Rolle/Name und übertragen Sie die Aktion an den üblichen Testhost.

`button.rs`

```rust
use ffcrate::{Align, ButtonVariant, Node, component, hooks::Scope, view};

#[component]
fn button(cx: &mut Scope<'_>) -> Node {
    let saved = use_state(|| false);
    let save = on_press(|e| saved.set(e, true));
    let label = if *saved.get() {
        "preserved"
    } else {
        "Keeping the report"
    };
    view! {
        <Column align={Align::Center}>
            <Button key={save} action={save} label={label}
                    variant={ButtonVariant::Primary} enabled={!*saved.get()}/>
        </Column>
    }
}
```

**Änderungen überprüfen**

Nach Drücken sollte sich der verfügbare Text der Schaltfläche ändern.

[Referenz zum Beispiel](/de/components/button/)

### Navigation, Bilder und Semantik

Führen Sie ein Szenario ohne Kopf durch, bestätigen Sie dann den nativen Fokus und Zurück auf dem Gerät.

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

Überprüfen Sie die Rückkehr zum Entwurf und lesen Sie vom Bildschirmleser.

[Referenz zum Beispiel](/de/libraries/routing/)

## Ergebnis prüfen

Spielen Sie den Test über Tap / Input / Scrollen und vergleichen Sie Bilder mit den gleichen Größen, Schriftarten und Plattform.

## Was FFCrate unterstützt

Golden Flutter passt keine Bytes mit anderen Renderern. FFCrate Benchmark.

[FFCrate-Dokumentation](/de/api/#ffcrate-testkit) · [Primärquelle](https://docs.flutter.dev/testing)
