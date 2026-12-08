# Lottie → FFCrate

Bibliothek · Teilabdeckung

32.786 GitHub · Lottie-Web-Sterne bei 2026-12-04. [Indikatorquelle](https://github.com/airbnb/lottie-web)

## API-Zuordnung

| Im Originalentwurf | Im FFCrate |
| --- | --- |
| `Lottie JSON, TGS, dotLottie` | `Lottie::parse, DotLottie::animation, Node::lottie_frame` |
| `markers, playSegments, dotLottie themes` | `Playback, Lottie::markers, DotLottie::animation_with_theme` |

## Funktion portieren

Öffne Lottie-JSON oder TGS mit `Lottie::parse`. Wähle im dotLottie-Archiv eine Komposition mit `DotLottie::animation`. Aktiviere `lottie`, um ein Einzelbild in der Szene zu rendern.

### Komposition laden und Einzelbild rendern

Parse die Datei einmal und halte die Komposition in der App. Verwende `Lottie::parse_with_assets` für JSON mit Dateiverweisen, die dein Asset-Loader auflöst. Übergib der Ansicht das aktuelle Bild.

`lottie_frame.rs`

```rust
use ffcrate::{
    Node,
    media::animation::{DotLottie, Error, Lottie, Palette},
    view,
};

fn open_animation(bundle: &[u8], animation: &str) -> Result<Lottie, Error> {
    DotLottie::parse(bundle)?.animation(animation)
}

fn animation_view(clip: &Lottie, frame: f64) -> Result<Node, Error> {
    let art = Node::lottie_frame(clip, frame, [144, 144], Palette::default())?
        .accessible_name("Orbit animation");
    Ok(view! { <View>{art}</View> })
}
```

**Änderungen überprüfen**

Öffne eine mitgelieferte Komposition und vergleiche erstes, mittleres und letztes Bild mit dem ursprünglichen Player.

### Abspielposition halten und fehlende Effekte behandeln

Halte Segment und Zeit in `Playback`. Wähle in dotLottie 2 ein benanntes Theme mit `animation_with_theme` und behalte beim Wechsel das aktuelle Bild bei. Meldet `unsupported()` einen benötigten Effekt, liefere für diese Komposition ein vorgerendertes Asset mit.

**Änderungen überprüfen**

Pausiere an einer Markierung, wechsle das Theme und spiele weiter. Prüfe, ob das Bild im selben Segment bleibt.

## Ergebnis prüfen

Spiele Orbit in der Animation-Story ab, pausiere und wähle Step. Wechsle die Palette und prüfe, ob die Bildnummer gleich bleibt. Vergleiche deine Komposition in beiden Playern bei denselben Einzelbildern.

## Was FFCrate unterstützt

Der Renderer unterstützt 2D-Formen, Verläufe, Masken, Mattes, PNG und exportierte Textglyphen. Für erweiterte After-Effects-Effekte, Expressions und dotLottie-Zustandsautomaten brauchst du eine andere Darstellung. Prüfe vor dem Release Lottie::unsupported und vergleiche die gerenderten Bilder.

[FFCrate-Dokumentation](/de/libraries/animation/) · [Primärquelle](https://lottie.github.io/lottie-spec/1.0.1/)
