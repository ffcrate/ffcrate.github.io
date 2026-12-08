# Checkbox

Zeige ausgewählt, nicht ausgewählt oder gemischt an, etwa bei „Alle auswählen“.

Plattformen - macOS, Windows und das Web.

[Storybook-Steuerungen](/playground/components/checkbox/) · [Eingebautes Beispiel](/playground/embed/components/checkbox/)

## JSX

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let archived = use_state(|| false);
    let toggle = on_press(|e| archived.update(e, |value| !value));
    view! { <Checkbox key={toggle} action={toggle} label="Enable the archive" state={*archived.get()}/> }
}
```

## Beispiel

```rust
use ffcrate::{Align, CheckState, Node, component, hooks::Scope, view};

#[component]
fn checkbox(cx: &mut Scope<'_>) -> Node {
    let checked = use_state(|| false);
    let toggle = on_press(|e| checked.update(e, |value| !value));
    view! {
        <Column align={Align::Center} gap={9.0}>
            <Checkbox key={toggle} action={toggle} label="Verify item count" state={*checked.get()}/>
            <Checkbox key={41} action={0} label="Part of the operations are ready." state={CheckState::Mixed}/>
            <Checkbox key={42} action={0} label="The report is closed." state={true} enabled={false}/>
        </Column>
    }
}
```

## Methoden

- `new` ( `(u64, u64, text, impl Into<CheckState>)` ) - Schlüssel, Aktion, Signatur und Status.
- `CheckState` ( `Unchecked / Checked / Mixed` ) - Drei Zustände des Indikators: Das DOM verwendet falsche, wahre und gemischte Werte.
- `enabled` ( `bool` ) - Switching Verfügbarkeit.

### Unabhängige Wahl

Halten Sie die Gallen im Modell. Bei `Press` berechnen Sie die Wertwert und übertragen Sie sie bei der nächsten Render. Einige Gallen in Form können unabhängig geändert werden.

### Gemischte Zustände

Zeigen Sie `CheckState::Mixed` in der Liste-Titel, wenn ein Teil der Zeilen ausgewählt wird. Die Regel des nächsten Druckers definiert die Anwendung, z. B. wählen Sie alle, wenn nur ein Teil ausgewählt ist.

[Rust API](/api/rust/ffcrate/struct.Checkbox.html)
