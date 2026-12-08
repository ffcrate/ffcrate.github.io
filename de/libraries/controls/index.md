# Steuerelemente

Baue Formulare mit beschrifteten Feldern, Schaltflächen, Schaltern und durchsuchbaren Auswahlmenüs.

Plattformen — macOS · Windows · Web.

`Field` stellt Beschriftung, Hilfe und Validierungsmeldung neben das Feld. Speichere den Wert im Modell oder Komponentenzustand.

Verwende `Select` für durchsuchbare Einzel- oder Mehrfachauswahl. Auslöser und Optionszeilen kannst du selbst gestalten.

## Schnellstart

macOS oder Windows · aus der Wurzel des Reservators

```sh
cargo run --locked --offline -p ffcrate-gallery
```

Öffnen Sie die Controls, ändern Sie den Feldwert und klicken Sie auf Advance. Select zeigt Suche und mehrfache Auswahl an.

## JSX

```rust
use ffcrate::{CheckState, Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let done = use_state(|| false);
    let toggle = on_press(|e| done.update(e, |value| !value));
    let checked = *done.get();

    view! {
        <Column gap={9.0}>
            <Checkbox key={toggle} action={toggle} label="Verify item count" state={checked}/>
            <Checkbox key={12} action={0} label="Part of the operations are ready." state={CheckState::Mixed}/>
            <Checkbox key={13} action={0} label="Project complete" state={true} enabled={false}/>
        </Column>
    }
}
```

## Verwendung

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let done = use_state(|| false);
    let toggle = on_press(|e| done.update(e, |value| !value));
    let checked = *done.get();

    view! {
        <Column gap={9.0}>
            <Checkbox key={toggle} action={toggle} label="Draft reviewed" state={checked}/>
            <Text text={if checked { "Ready to submit" } else { "Awaiting review" }}/>
        </Column>
    }
}
```

## Rust API

### Knoten und Zustände

- [`Button`](/api/rust/ffcrate/struct.Button.html) Größe, Variante, Verfügbarkeit, Lade- und Berührungszone.
- [`ButtonGroup`](/api/rust/ffcrate/struct.ButtonGroup.html) Eine Gruppe von Buttons mit unabhängigen Aktionen.
- [`Progress`](/api/rust/ffcrate/struct.Progress.html) Messbare Skala oder Erwartungsindikator.

### Feld und Wahl

- [`Field`](/api/rust/ffcrate/struct.Field.html) Feld mit Signatur, Hinweis, Art der Eingabe und Fehler.
- [`Select`](/api/rust/ffcrate/struct.Select.html) Einzel- oder Mehrfachauswahl, Suche und eigenes Design.
- [`SelectState`](/api/rust/ffcrate/struct.SelectState.html) Wählen, anfordern und öffnen Sie das Menü.
- [`Checkbox`](/api/rust/ffcrate/struct.Checkbox.html) Ein Flag mit normalem und gemischtem Zustand.
- [`RadioGroup`](/api/rust/ffcrate/struct.RadioGroup.html) Gegenseitig exklusive Wahl mit Tastaturnavigation.
- [`Switch`](/api/rust/ffcrate/struct.Switch.html) - Dual-Position Switch.

## Beschränkungen

- Fehlerbeschreibung Field zeigt den Status, den die Anwendung angegeben hat. Die Überprüfung und die Speicherregeln werden durch Ihre Szenen ausgeführt.
