# Pressable

Lass eigene Inhalte auf Drücken und Tastaturaktivierung reagieren.

Plattformen - macOS, Windows und das Web.

[Storybook-Steuerungen](/playground/components/pressable/) · [Eingebautes Beispiel](/playground/embed/components/pressable/)

## JSX

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let count = use_state(|| 0_u32);
    let press = on_press(|e| count.update(e, |n| n.saturating_add(1)));
    view! { <Pressable key={press} action={press} class="p-3 rounded-lg bg-control ripple">
        <Text text={format!("Press: {}", count.get())}/>
    </Pressable> }
}
```

## Beispiel

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn pressable(cx: &mut Scope<'_>) -> Node {
    let done = use_state(|| false);
    let confirm = on_press(|e| done.update(e, |checked| !checked));
    let note = if *done.get() {
        "Verified"
    } else {
        "Press the card."
    };
    view! {
        <Pressable key={confirm} action={confirm} class="p-3 bg-accent-soft rounded-lg ripple">
            <Text text={note}/>
        </Pressable>
    }
}
```

## Methoden

- `action` ( `u64` ) - Aktivierung durch Zeiger oder Tastatur.
- `enabled` ( `bool` ) - Ob der Knoten an der Verarbeitung der Aktionen beteiligt ist.
- `ripple` ( `Color` ) - Die Farbe des Druckeffekts. `ripple` Wählen Sie es auf dem Motiv.

### Proprielle Inhalte

Geben Sie eine Klickschart mit einem Bild und zwei Unterschriften. Fügen Sie einen offenen Namen über `accessible_name`, wenn der sichtbare Text fehlt oder unendlich ist.

### Druck und Geste

Verarbeiten `Press` in der Bühne. Die Druck wird bei der Freisetzung des Indikatoren bestätigt. Der drehende Elternteil nimmt die begonnenen Übersetzung ab. Für Grenzen und einzelne Phasen verbinden Sie GestureDetector.

[Rust API](/api/rust/ffcrate/struct.Node.html#method.pressable)
