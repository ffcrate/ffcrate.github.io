# Switch

Schalte eine Einstellung ein oder aus und gib ihren aktuellen Zustand weiter.

Plattformen - macOS, Windows und das Web.

[Storybook-Steuerungen](/playground/components/switch/) · [Eingebautes Beispiel](/playground/embed/components/switch/)

## JSX

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let sounds = use_state(|| true);
    let toggle = on_press(|e| sounds.update(e, |value| !value));
    view! { <Switch key={toggle} action={toggle} label="The sound of notifications" checked={*sounds.get()}/> }
}
```

## Beispiel

```rust
use ffcrate::{Align, Node, component, hooks::Scope, view};

#[component]
fn switch(cx: &mut Scope<'_>) -> Node {
    let enabled = use_state(|| true);
    let toggle = on_press(|e| enabled.update(e, |value| !value));
    view! {
        <Column align={Align::Center}>
            <Switch key={toggle} action={toggle} label="Automotive Update" checked={*enabled.get()}/>
        </Column>
    }
}
```

## Methoden

- `new` ( `(U64, U64, text and bool)` ) - Schlüssel, Aktion, Signatur und Zustand ein.
- `enabled` ( `bool` ) - Ermöglicht es Ihnen, die Einstellungen zu ändern.

### Sofortige Einstellung

Verwenden Sie für Parameter wie „Show Evaluations“ bei `Press` die Bulletin-Wert im Modell aktualisieren und die Einstellung auf den Rest des Bildschirms anwenden.

### Nachhaltige Namen

Die Unterschrift beschreibt die Einstellung bei beiden Positionen. in DOM wird der Wert separat durch die Semantik des Schaltstellers verkündet.

[Rust API](/api/rust/ffcrate/struct.Switch.html)
