# GestureDetector

Melde Phasen von Tippen, Ziehen, Zoomen und anderen konfigurierten Gesten an die Szene.

Plattformen - macOS, Windows und das Web.

[Storybook-Steuerungen](/playground/components/gesture-detector/) · [Eingebautes Beispiel](/playground/embed/components/gesture-detector/)

## JSX

```rust
use ffcrate::{ActionKind, Gesture, Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let offset = use_state(|| 0_f32);
    let drag = on(ActionKind::PanMove, |e| offset.set(e, e.action.delta.x));
    view! { <GestureDetector key={drag} action={drag} gestures={Gesture::PAN} class="p-4 bg-accent-soft">
        <Text text={format!("Shift: {:.0}", offset.get())}/>
    </GestureDetector> }
}
```

## Beispiel

```rust
use ffcrate::{ActionKind, ColorRole, Gesture, Node, component, hooks::Scope, view};

#[component]
fn gesture_detector(cx: &mut Scope<'_>) -> Node {
    let distance = use_state(|| 0_i32);
    let drag = on(ActionKind::PanMove, |e| {
        distance.set(e, e.action.delta.x.round() as i32)
    });
    view! {
        <GestureDetector key={drag} action={drag} gestures={Gesture::PAN} height={98.0}
                         padding={15.0} background_role={ColorRole::AccentSoft} radius={9.0}>
            <Text text={format!("Drag horizontally: {} px", distance.get())}/>
        </GestureDetector>
    }
}
```

## Methoden

- `Node::gestures` ( `Gesture` ) - Erkennbare Gestenmaske für Node::detector .
- `gesture_config` ( `GestureConfig` ) — Aktivierungsbedingungen und Zusammensetzung.
- `on_gesture` ( `(Gesture, GesturePhase, u64)` ) - Aktion einer bestimmten Geste und Phase.
- `on_pointer` ( `u64` ) - Aktion für unverarbeitete Zeigerereignisse.

### Erkenntnis

Wählen Sie eine Reihe von Gesten für die Oberfläche. Im Beispiel sind Druck, Überlaufen, zwei Indikatoren-Skala und langen Druck verfügbar. Die Szene erhält ein Ereignis mit Koordinaten und, für geeignete Gesten, Geschwindigkeit oder Größe.

### Die Schwankungen und die zusammengeführten Geste

`GestureConfig` festlegt Entfernung, Verzögerung, zulässige Ackennräume und die Reihenfolge der konkurrierenden Erkennern. Registrierung der erforderlichen Phasen über `on_gesture`. Übertragen `on_pointer`, wenn ein Erkenner über den Rohphasen des Indikators benötigt wird.

[Rust API](/api/rust/ffcrate/struct.GestureDetector.html)
