# Rive → FFCrate

Bibliothek · muss hinzugefügt werden

1.275 Sterne GitHub · Rive native Laufzeit bei 2026-12-04. [Indikatorquelle](https://github.com/rive-app/rive-runtime)

## API-Zuordnung

| Im Originalentwurf | Im FFCrate |
| --- | --- |
| `Rive artboard, triggers, inputs` | Enum-Status, Motion, Teams |
| `.riv assets, mesh, runtime` | Vektor Posen oder Fallback Video |

## Funktion portieren

Für einfache Szenen, Bewegungskonturen, Bewegung und einen getippten Übergangsgraphen, für komplexe, exportieren Sie weiter in ein überprüfbares Format zusammen mit einem Zustandsvertrag.

### Zustandsmaschinenparameter

Markieren Sie Übergangseingaben und Warteregeln, bestätigen Sie für ein interaktives Asset das Backend oder übertragen Sie einfache Zustände in Szene.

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

Geben Sie den Trigger während der aktiven Animation und vergleichen Sie den Übergang.

### Exporte und Reserveressourcen

Das grundlegende visuelle Szenario express Motion. Interaktivität der komplexen Komposition speichern Sie den Adapter, statische oder Video-Fallback vereinbaren separat.

`video.rs`

```rust
#[cfg(feature = "video")]
use ffcrate::{
    system::{Request, Source},
    video::{Control, PlaybackOptions, Player},
};

#[cfg(feature = "video")]
fn play_inline(source: &Source) -> Request {
    Player::new(40).open_inline(41, source, PlaybackOptions::default())
}

#[cfg(feature = "video")]
fn pause() -> Request {
    Player::new(40).control(42, Control::Pause)
}

#[cfg(feature = "video")]
fn close() -> Request {
    Player::new(40).close(43)
}
```

**Änderungen überprüfen**

Überprüfen Sie den visuellen Rahmen und das akzeptable Verhalten offline.

## Ergebnis prüfen

Überprüfen Sie das Umschalten mehrerer Eingänge, den vorherigen Frame bei Stornierung und die Stabilität der Größe des Musters.

## Was FFCrate unterstützt

Importe .riv und Rive Editor/Runtime Integration sind nicht verfügbar.

[FFCrate-Dokumentation](/de/libraries/animation/) · [Primärquelle](https://github.com/rive-app/rive-runtime)
