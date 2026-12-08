# Qt Graphen → FFCrate

Bibliothek · Teilabdeckung

## API-Zuordnung

| Im Originalentwurf | Im FFCrate |
| --- | --- |
| `GraphsView, LineSeries, ValueAxis` | ffcrate-charts und vorbereitete Serie |
| `GraphsView gestures, Q3D scatter` | GestureDetector, 2D Chart oder GPU Adapter |

## Funktion portieren

Serie, Achsen, Signaturen und Benutzerauswahl an ffcrate-chart-Typen anhängen. die Punktaggregation aus dem Komponentenbaum entfernen.

### Serien, Achsen und Legenden

Übertragen Sie die Serien-IDs, Signaturen und Bereiche vom Graphen zum Modell. Bereiten Sie die Punkte vor, bevor Sie das Rendern aufrufen.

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

Vergleichen Sie den Bereich mit dem negativen Punkt und der leeren Serie.

### Auswahlmöglichkeiten, Spins und Hinweise

Speichern Sie Auswahl und Pan/Zoom als separate Aktionen. Behalten Sie die 3D-Ansicht hinter einem spezialisierten Render.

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

Überprüfen Sie den Treffertest und stornieren Sie die Bewegung am Rand.

[Referenz zum Beispiel](/de/components/gesture-detector/)

## Ergebnis prüfen

Vergleichen Sie Bereiche, Datenlücken, Hover-Leistung und Serienlänge.

## Was FFCrate unterstützt

Stellen Sie für dreidimensionale Graphen und spezialisierte Qt-Shader Ihre eigene Oberfläche zur Verfügung.

[FFCrate-Dokumentation](/de/api/#ffcrate-charts) · [Primärquelle](https://doc.qt.io/qt-6/qtgraphs-index.html)
