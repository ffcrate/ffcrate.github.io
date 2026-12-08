# Embedded Slint / Embedded-Grafiken → FFCrate

APIs und Standards · Sie müssen hinzufügen

## API-Zuordnung

| Im Originalentwurf | Im FFCrate |
| --- | --- |
| `no_std, Display, Platform` | Externer Canvas Host und Input Protocol |
| `DrawTarget, dirty region` | Canvas, Begrenzung des Kompositionsbereichs |

## Funktion portieren

Wählen Sie Anzeige, RAM, Eingabe und Bildrate. Lassen Sie das Rust-Verzeichnis ohne std, wo es es unterstützt, definieren Sie Ihre eigene Canvas- und Frame-Pipeline und verschieben Sie dann einen kleinen Bildschirm.

### Eingabe, Anzeige und Speicher

Sperren Sie die ABI-Anzeige, die Eingabetypen und das Speicherbudget. Wählen Sie einen Bildschirm aus, bevor die gesamte Anwendung migriert wird.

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

Messen Sie Speicher und Latenzeingabe auf einem bestimmten Gerät.

### Pixel-Ausgabe und Teil-Updates

Koordinaten, Größen und Aktualisierungsbereiche anpassen. Wenn Sie kein Backend haben, speichern Sie die Kartenausgabe für den Adapter.

`composition.rs`

```rust
use ffcrate::{Node, view};

fn order_row(title: &str, urgent: bool) -> Node {
    view! {
        <Row class="items-center gap-2">
            <Text text={title}/>
            {if urgent { <Text text="Urgent"/> }}
        </Row>
    }
}
```

**Änderungen überprüfen**

Überprüfen Sie die Ecken des Bildschirms und arbeiten Sie mit einem minimalen Puffer.

## Ergebnis prüfen

Sammle ein Targetboard, messe RAM/Flash, Touch Latenz und Re-Zeichnung ohne Hardware-Beschleunigung.

## Was FFCrate unterstützt

Es gibt keine vorgefertigten BSP, HAL für Boards, Scheduler und Displaytreiber in FFCrate.

[FFCrate-Dokumentation](/de/libraries/core/) · [Primärquelle](https://docs.slint.dev/latest/docs/slint/guide/platforms/embedded/)
