# Iced Canvas → FFCrate

APIs und Standards · Teilabdeckung

## API-Zuordnung

| Im Originalentwurf | Im FFCrate |
| --- | --- |
| `canvas::Program, Frame, Geometry` | Vector/Canvas und der Zustand der Szene |
| `Cursor, canvas::Cache, Program::update` | GestureDetector, Zustandssnapshot und explizite Invalidierung |

## Funktion portieren

Zerlegen von Program::draw /update, Geometrie-Cache und Interaktions-Mapping. Übertragen Sie die Geometrie in Vector/Canvas, verknüpfen Sie die Grenzen mit einem bestimmten Viewport.

### Canvas-Programm und Layer

Separate unveränderliche Pfade und Farbe. Für interaktive Grafiken, behalten Sie die Transformation im Modell.

`icon.rs`

```rust
use crate::ControlIcon;
use ffcrate::{Align, ColorRole, IconSize, Node, hooks::Scope, view};

fn icon(_cx: &mut Scope<'_>) -> Node {
    view! {
        <Row align={Align::Center} gap={8.0}>
            <Icon glyph={ControlIcon::Checkmark} icon_size={IconSize::L} color_role={ColorRole::Positive}/>
            <Text text="Project ready"/>
        </Row>
    }
}
```

**Änderungen überprüfen**

Vergleichen Sie die Koordinaten von Knoten bei Größe und hohem DPI.

[Referenz zum Beispiel](/de/components/icon/)

### Kurier, Cache und Ungültigkeit

Deaktivieren Sie das Muster, wenn sich die Daten ändern, nicht jedes Mal, wenn sich der Cursor ohne Aktion bewegt.

`gesture_detector.rs`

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

**Änderungen überprüfen**

Überprüfen Sie den Treffertest und stornieren Sie außerhalb von Canvas.

[Referenz zum Beispiel](/de/components/gesture-detector/)

## Ergebnis prüfen

Überprüfen Sie Drag und Zoom um den Cursor, ändern Sie die Größe, zeichnen Sie neu und Cache-Clearing.

## Was FFCrate unterstützt

Seine Pipeline Iced und sein Farb-Backend bleiben mit APIs inkompatibel.

[FFCrate-Dokumentation](/de/api/#ffcrate-graphics) · [Primärquelle](https://docs.iced.rs/iced/widget/canvas/index.html)
