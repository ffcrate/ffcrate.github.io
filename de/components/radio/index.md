# Radio

Zeige eine Option in einer Gruppe mit genau einer Auswahl an.

Plattformen - macOS, Windows und das Web.

[Storybook-Steuerungen](/playground/components/radio/) · [Eingebautes Beispiel](/playground/embed/components/radio/)

## JSX

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn example(_cx: &mut Scope<'_>, selected: bool) -> Node {
    let choose = on_press(|e| e.model.set("section", "offset"));
    view! { <Radio key={choose} action={choose} label="Offset printing" checked={selected}/> }
}
```

## Beispiel

```rust
use ffcrate::{Align, Node, component, hooks::Scope, view};

#[component]
fn radio(cx: &mut Scope<'_>) -> Node {
    let selected = use_state(|| false);
    let choose = on_press(|e| selected.set(e, true));
    view! {
        <Column align={Align::Center}>
            <Radio key={choose} action={choose} label="Design" checked={*selected.get()}/>
        </Column>
    }
}
```

## Methoden

- `new` ( `(U64, U64, text and bool)` ) - Schlüssel, Aktion, Unterschrift und Wahlzeichen.
- `enabled` ( `bool` ) - Kann die Option aktiviert werden?

### Eine Option

Radio Zeichnen Sie ein Punkt aus dem Set. Wählen Sie für den kompletten Set RadioGroup und geben Sie jedem Punkt eine ID an und speichern Sie die ausgewählte ID in das Modell.

### Abgeschlossener Punkt

Wenn eine Aktion nicht verfügbar ist, lassen Sie die Beschriftung sichtbar und setzen Sie `enabled(false)`. Verwenden Sie im Gruppen-Handler `Action::target`, um die Aktion zu bestimmen.

[Rust API](/api/rust/ffcrate/struct.Radio.html)
