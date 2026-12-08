# Gesten

Erkenne Tippen, Ziehen und Multitouch-Gesten. Kombiniere Erkenner und verarbeite die Phasen, die deine Szene braucht.

Plattformen — macOS · Windows · Web.

Erkenner verarbeiten Tippen, langes Drücken, Ziehen, Wischen, Pinch und Rotation. Lege Aktivierungsschwellen und die Phasen für Aktionen fest.

Lass Erkenner gleichzeitig arbeiten oder um die Eingabe konkurrieren. Kombiniere für eine eigene Geste Zeigerereignisse oder die Phasen einer Ziehgeste.

## Schnellstart

macOS oder Windows · aus der Wurzel des Reservators

```sh
cargo run --locked --offline -p ffcrate-gallery
```

Öffnen Sie Gestures. Überprüfen Sie die Geste auf dem Indikatorbereich und Horizontale Bewegungsbegrenzungen.

## JSX

```rust
use ffcrate::{ActionKind, ColorRole, Gesture, GestureConfig, Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let distance = use_state(|| 0_i32);
    let drag = on(ActionKind::PanMove, |e| {
        distance.set(e, e.action.delta.x.round() as i32)
    });
    let config = GestureConfig {
        pan_distance: 12.0,
        ..GestureConfig::default()
    };
    let label = format!("Horizontal offset: {} px", distance.get());

    view! {
        <GestureDetector key={drag} action={drag} gestures={Gesture::PAN} gesture_config={config}
                         height={98.0} padding={14.0} radius={10.0}
                         background_role={ColorRole::AccentSoft}>
            <Text wrap={true} text={label}/>
        </GestureDetector>
    }
}
```

## Verwendung

```rust
use ffcrate::{ActionKind, Gesture, GestureConfig, Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let distance = use_state(|| 0_i32);
    let drag = on(ActionKind::PanMove, |e| {
        distance.set(e, e.action.delta.x.round() as i32)
    });
    let config = GestureConfig {
        pan_distance: 12.0,
        ..GestureConfig::default()
    };
    let label = format!("Horizontal offset: {} px", distance.get());

    view! {
        <GestureDetector key={drag} action={drag} gestures={Gesture::PAN} gesture_config={config}
                         class="p-3 bg-accent-soft rounded-lg" height={80.0}>
            <Text text={label}/>
        </GestureDetector>
    }
}
```

## Rust API

### Erkennungsmittler

- [`Gesture`](/api/rust/ffcrate/struct.Gesture.html) - Drücken, Schwenken, Klemmen, Wenden, schnelles Swipe und Schweben.
- [`GestureDetector`](/api/rust/ffcrate/struct.GestureDetector.html) - Erkennt Gesten von Zeigerereignissen.
- [`GestureConfig`](/api/rust/ffcrate/struct.GestureConfig.html) Limits für Aktivierung, Geschwindigkeit, Richtung und Anzahl der Zeiger.
- [`GestureComposition`](/api/rust/ffcrate/enum.GestureComposition.html) Simultane oder kompetitive Anerkennung.

### Phasen und Ereignisse

- [`GestureEvent`](/api/rust/ffcrate/struct.GestureEvent.html) Bewegung, Geschwindigkeit, Maßstab, Winkel und Phase.
- [`Node::on_gesture`](/api/rust/ffcrate/struct.Node.html#method.on_gesture) Separate Aktion für die ausgewählte Geste und Phase.
- [`Node::on_pointer`](/api/rust/ffcrate/struct.Node.html#method.on_pointer) - Abonnement für den Rohfluss des Zeigers.

## Beschränkungen

- Verwenden Sie ein Sensorgerät, um die Milizung zu überprüfen. Bei Konflikten mit Pan und Drehen setzen Sie die Grenzen der Auge fest.
