# egui_plot → FFCrate

Bibliothek · Teilabdeckung

494 GitHub Sterne bei 2026-12-04. [Indikatorquelle](https://github.com/emilk/egui_plot)

## API-Zuordnung

| Im Originalentwurf | Im FFCrate |
| --- | --- |
| `PlotPoints, Line, Legend` | ffcrate-charts und vorbereitete Serie |
| `PlotUi, PlotBounds, allow_zoom` | GestureDetector, Grafikparameter, Tooltip |

## Funktion portieren

Übersetzen Sie Serie, Viewport und Zoom in ffcrate-charts . Setzen Sie Snap / Hover und Legende in Ereignisse, kartieren Sie das Koordinatensystem.

### Reihen, Äxte und Unterschriften

Verdünnen Sie die stabilen Serien-IDs und die aktuellen Achseinstellungen, übertragen Sie die Zahlen nach Berechnung und Filterung des Domänenmodells in den Graphen.

`typed_state.rs`

```rust
#[derive(Clone, Debug, Default, PartialEq, Eq)]
struct Orders {
    selected: Option<u64>,
}

enum Message {
    Select(u64),
    Leave,
}

fn reduce(state: &mut Orders, message: Message) {
    state.selected = match message {
        Message::Select(id) => Some(id),
        Message::Leave => None,
    };
}
```

**Änderungen überprüfen**

Vergleichen Sie Punktreihenfolge, Bereich und Datenbruchverhalten.

### Pan, Zoom und Tooltip

Legen Sie die Regeln für die Kompatibilität von Skalierung/Übersetzung und Bildlauf fest.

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

Überprüfen Sie das Rad/Drag, setzen Sie es zurück und leeren Sie die Reichweite.

[Referenz zum Beispiel](/de/components/gesture-detector/)

## Ergebnis prüfen

Prüfen Sie Werte an Bereichsgrenzen, prompte Genauigkeit, Vergrößerung, Reset, NaN und lange Reihen.

## Was FFCrate unterstützt

Grafiktypen und GPU-Leistung müssen mit dem genauen Szenario des Benutzers verglichen werden.

[FFCrate-Dokumentation](/de/api/#ffcrate-charts) · [Primärquelle](https://docs.rs/egui_plot/latest/egui_plot/)
