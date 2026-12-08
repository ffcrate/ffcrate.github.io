# Embedded-Grafiken → FFCrate

Bibliothek · Benötigt einen Adapter

1.355 GitHub-Sterne bei 2026-12-04. [Indikatorquelle](https://github.com/embedded-graphics/embedded-graphics)

## API-Zuordnung

| Im Originalentwurf | Im FFCrate |
| --- | --- |
| `DrawTarget, PrimitiveStyle, PixelColor` | Vector/Canvas, Hardware-Backend |
| `Display, OriginDimensions, framebuffer` | Anzeigelinie |

## Funktion portieren

Wählen Sie den Anzeigetreiber und konvertieren Sie die Zeichnungsoperationen in eine Canvas-Implementierung. Beginnen Sie mit einem kleinen Bildschirm mit stabilen Tasten und passen Sie die Eingabe, die Rahmengröße und den Speicher an.

### Primitiven, Koordinaten und Farbe

Speichern Sie Auflösung, Geometrie und Bitformat. Die einfachsten Symbole können in gängigen Begriffen ausgedrückt werden; überprüfen Sie die Ausgabekompatibilität auf dem Display.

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

Vergleichen Sie die Kanten der Figur und das Alpha auf der Zielpalette.

[Referenz zum Beispiel](/de/components/icon/)

### Rahmen, Speicher und Adapter des Geräts

Bestimmen Sie das Rahmenformat und die Reihenfolge der Fahreraufrufe.Sie werden die Interaktion eines Pilotbildschirms erleben, bevor Sie den Rest der Benutzeroberfläche ändern.

`host_command.rs`

```rust
enum Command {
    OpenOrder(u64),
    Cancel,
}

fn decode(name: &str, payload: &str) -> Option<Command> {
    match name {
        "open-order" => Some(Command::OpenOrder(payload.parse().ok()?)),
        "cancel" if payload.is_empty() => Some(Command::Cancel),
        _ => None,
    }
}
```

**Änderungen überprüfen**

Überprüfen Sie die Speicherbeschränkung und -eingabe ohne einen Fensterhost.

## Ergebnis prüfen

Messen Sie den RAM, das Frame-Budget und die Antwortzeit auf einem bestimmten Board.

## Was FFCrate unterstützt

Das Board und Framebuffer benötigen einen eigenen Host.

[FFCrate-Dokumentation](/de/libraries/core/) · [Primärquelle](https://docs.rs/embedded-graphics/latest/embedded_graphics/)
