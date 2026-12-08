# react-native-safe-area-context → FFCrate

Bibliothek · Kann umgezogen werden

2.772 GitHub-Sterne bei 2026-12-04. [Indikatorquelle](https://github.com/AppAndFlow/react-native-safe-area-context)

## API-Zuordnung

| Im Originalentwurf | Im FFCrate |
| --- | --- |
| `SafeAreaProvider, useSafeAreaInsets` | `Scope::use_safe_area, SafeArea` |
| `initialWindowMetrics, metrics update` | `use_viewport, ViewportSnapshot` |

## Funktion portieren

Übersetzen Sie den Provider und haken Sie die Einsätze in das Safe-Area-FFCrate-Bild. Passieren Sie die bereits verwendeten Kanten an den verschachtelten Bäumen und fügen Sie die Einbuchtung einmal hinzu.

### Grenze des Sicherheitsbereichs

Prüfen Sie, wo das Betriebssystem oder Elternteil den Edge bereits verbraucht hat. Fügen Sie nur die verbleibenden Einsätze und Ihre eigene Polsterung hinzu.

`use_safe_area.rs`

```rust
#[cfg(feature = "safe-area")]
fn inset_panel(cx: &mut ffcrate::hooks::Scope<'_>) -> ffcrate::Node {
    let insets = cx
        .use_safe_area()
        .unwrap_or(ffcrate::SafeArea::ZERO)
        .insets();
    let padding = ffcrate::Edges {
        top: insets.top() + 12.0,
        bottom: insets.bottom() + 12.0,
        left: insets.left() + 12.0,
        right: insets.right() + 12.0,
    };
    ffcrate::view! {
        <View class="bg-canvas" padding_edges={padding}>
            <Heading level={1} text="Orders" />
        </View>
    }
}
```

**Änderungen überprüfen**

Überprüfen Sie den oberen Bereich mit dem Ausschnitt und keine doppelte Einbuchtung.

[Referenz zum Beispiel](/de/libraries/hooks/#api)

### Erster Frame und Turn

Verwenden Sie vor der ersten Messung das gewählte Fallback und machen Sie nach dem Drehen ein konsistentes Bild, wenn die Entscheidung sowohl von der Größe als auch von der Ausrichtung abhängt.

`use_viewport.rs`

```rust
#[cfg(all(feature = "dimensions", feature = "orientation"))]
fn geometry_status(cx: &mut ffcrate::hooks::Scope<'_>) -> ffcrate::Node {
    let status = match cx.use_viewport() {
        Some(snapshot) => format!(
            "{} px · {:?} · revision {}",
            snapshot.dimensions.content().width(),
            snapshot.orientation.screen,
            snapshot.revision
        ),
        None => "Waiting for window measurement".to_owned(),
    };
    ffcrate::view! { <Text text={status} /> }
}
```

**Änderungen überprüfen**

Vergleichen Sie Cold Entry, Rotation und Systemgrößenänderung von Text.

[Referenz zum Beispiel](/de/libraries/hooks/#api)

## Ergebnis prüfen

Überprüfen Sie den ersten Frame, Turn, Bildschirmausschnitt und Tastatur.

## Was FFCrate unterstützt

Die Verteilung der Einbuchtungen zwischen System und eigenen Paneelen wird durch die Anwendung bestimmt.

[FFCrate-Dokumentation](/de/api/#ffcrate-safe-area) · [Primärquelle](https://appandflow.github.io/react-native-safe-area-context/)
