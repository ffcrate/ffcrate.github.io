# UIKit → FFCrate

SDK · Benötigt einen Adapter

## API-Zuordnung

| Im Originalentwurf | Im FFCrate |
| --- | --- |
| `UIViewController, UITableView, UIStackView` | `Scene, View, FlashList` |
| `addChild, delegate, safeAreaInsets` | Eingebettet, Viewport, Nachrichten |

## Funktion portieren

Wählen Sie einen Bildschirm unter einem UIViewController. Speichern Sie übergeordnete Navigation, Tastaturmanager und Rechte. FFCrate Oberfläche verbinden Sie sich über Embedded und Canvas Implementierung, Delegierte weisen Ereignisse zu.

### UIViewController und Liste

Beseitigen Sie die Verantwortung des Controllers für Daten und Eingaben. Bewegen Sie die Tabelle um stabile Segmente und Zeilenhöhe.

`flash_list.rs`

```rust
use ffcrate::{FlashItem, Node, hooks::Scope, view};

fn flash_list(_cx: &mut Scope<'_>) -> Node {
    let items = (1..=50).map(|i| FlashItem::new(i, format!("Project {i:02}"), "Design"));
    view! { <FlashList key={13} height={160.0} row_height={38.0} overscan={2} items={items}/> }
}
```

**Änderungen überprüfen**

Öffnen Sie die Liste mit gemischten Höhen, ändern Sie den dynamischen Typ.

[Referenz zum Beispiel](/de/components/flash-list/)

### Delegieren, Delegieren und Sicherer Bereich

Speichern Sie UIKit als Elternteil der Szene. Passieren Sie den sicheren Bereich und die Dimensionen einmal und die Backups durch ein bekanntes Protokoll.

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

Überprüfen Sie den Zug, die Tastatur und das Schließen des Containers.

## Ergebnis prüfen

Vergleichen Sie den Lebenszyklus mit Entlassung, Blatt, Rotation und Aufgabenwechsel, VoiceOver und nativen Gesten.

## Was FFCrate unterstützt

Es gibt keinen vorgefertigten automatischen UIViewController-Wrapper für jedes Projekt. UIKit API Integration wird durch den Anwendungsadapter gespeichert.

[FFCrate-Dokumentation](/de/api/#ffcrate-brownfield) · [Primärquelle](https://developer.apple.com/documentation/uikit)
