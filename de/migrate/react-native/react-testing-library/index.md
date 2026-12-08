# React Testing Library → FFCrate

Bibliothek · Teilabdeckung

19.706 GitHub Sterne bei 2026-12-04. [Indikatorquelle](https://github.com/testing-library/react-testing-library)

## API-Zuordnung

| Im Originalentwurf | Im FFCrate |
| --- | --- |
| `render, getByRole, userEvent` | FFCrate Harness, Zugängliche Rolle, Aktionen |
| `waitFor, findBy*, act` | Harness::tick, explizite Ressourcenzustände |

## Funktion portieren

Schreiben Sie die Tests um die verfügbaren Namen, Rollen und Benutzeraktionen. Führen Sie Szenenüberprüfungen in Testkit durch, lassen Sie Browserskripte in E2E.

### Rollensuche und Nutzer-Events

Use the same counter fixture and activate its button by accessible name. The FFCrate control recipe below supplies the button role. Connect the scene to Testkit.

**Исходная интеграция**

```tsx
const user = userEvent.setup();
render(<Counter />);
await user.click(screen.getByRole("button", { name: "Count 0" }));
expect(screen.getByRole("button", { name: "Count 1" })).toBeVisible();
```

**API FFCrate для переноса**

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

Click Count 0 and verify that the accessible button name changes to Count 1.

[Referenz zum Beispiel](/de/components/button/)

### Erwartung, Bereinigung und Asynchronität

Machen Sie das Warten mit dem Testhersteller reproduzierbar. Überprüfen Sie die Erwartung, das Ergebnis und die Bereinigung, ohne sich an die Details des inneren Baumes zu binden.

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

Nach dem Verlassen müssen Sie keinen neuen Text aus der abgeschlossenen Anfrage erhalten.

## Ergebnis prüfen

Vergleichen Sie den anfänglichen Fokus, die Formulareingabe und die Fehlererklärung mit denselben Eingabedaten.

## Was FFCrate unterstützt

Das Testen von Bibliotheks-DOM-Abfragen bleibt für die Webseite gültig.

[FFCrate-Dokumentation](/de/api/#ffcrate-testkit) · [Primärquelle](https://testing-library.com/docs/react-testing-library/intro/)
