# RadioGroup

Halte eine Auswahl für die Gruppe und wechsle mit den Pfeiltasten zwischen Optionen.

Plattformen - macOS, Windows und das Web.

[Storybook-Steuerungen](/playground/components/radio-group/) · [Eingebautes Beispiel](/playground/embed/components/radio-group/)

## JSX

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let night = use_state(|| false);
    let morning = on_press(|e| night.set(e, false));
    let evening = on_press(|e| night.set(e, true));
    view! {
        <RadioGroup key={cx.action("project")} label="Project">
            <Radio key={morning} action={morning} label="Morning." checked={!*night.get()}/>
            <Radio key={evening} action={evening} label="Nighttime" checked={*night.get()}/>
        </RadioGroup>
    }
}
```

## Beispiel

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn radio_group(cx: &mut Scope<'_>) -> Node {
    let downtime = use_state(|| false);
    let production = on_press(|e| downtime.set(e, false));
    let stoppage = on_press(|e| downtime.set(e, true));
    view! {
        <RadioGroup key={22} label="Indicator">
            <Radio key={production} action={production} label="Completed" checked={!*downtime.get()}/>
            <Radio key={stoppage} action={stoppage} label="Pending" checked={*downtime.get()}/>
        </RadioGroup>
    }
}
```

## Methoden

- `new` ( `(U64, text, Iterable<Radio>)` ) - Gruppenschlüssel, Name und Optionen in der Reihenfolge der Navigation.
- `Radio::enabled` ( `bool` ) - Schließt die ausgeschaltete Option von der Gruppentastatur aus.

### Ein Modell der Wahl

Bestimmen Sie `checked` jedes Radio durch die Vergleichung mit dem ID der ausgewählten Option. Wenn Sie auf den ID klicken, schreiben Sie die ID, damit die Indikatoren gleichzeitig aktualisiert werden.

### Keyboard

In DOM eine Gruppe hat eine Position in Tab-Rand. Die Schüsse bewegen die Fokus und die Auswahl nach verfügbaren Optionen. Geben Sie der Gruppe einen Namen, z. B. „Indikator“.

[Rust API](/api/rust/ffcrate/struct.RadioGroup.html)
