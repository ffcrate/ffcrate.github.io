# FlashList

Rendere den sichtbaren Ausschnitt einer langen Liste aus FlashItem-Werten mit Schlüsseln.

Plattformen - macOS, Windows und das Web.

[Storybook-Steuerungen](/playground/components/flash-list/) · [Eingebautes Beispiel](/playground/embed/components/flash-list/)

## JSX

```rust
use ffcrate::{FlashItem, Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>, records: Vec<FlashItem>) -> Node {
    let key = cx.action("lines");
    view! { <FlashList key={key} height={210.0} row_height={38.0} items={records}/> }
}
```

## Beispiel

```rust
use ffcrate::{FlashItem, Node, hooks::Scope, view};

fn flash_list(_cx: &mut Scope<'_>) -> Node {
    let items = (1..=50).map(|i| FlashItem::new(i, format!("Project {i:02}"), "Design"));
    view! { <FlashList key={13} height={160.0} row_height={38.0} overscan={2} items={items}/> }
}
```

## Methoden

- `items` ( `Iterable<FlashItem>` ) - Aufzeichnungen in der Reihenfolge der Anzeige.
- `row_height / overscan` ( `f32 / usize` ) - Gleiche Zeilenhöhe und Anzahl der Ersatzleitungen.
- `action` ( `u64` ) - ItemPress-Aktion für gedrückten Eintrag.

### Daten statt Holz

Übertragen Sie jede Aufzeichnung `FlashItem` mit einem ständigen ID, Namen und zweiten Zeilen. Für die Leistungsprüfung kann eine numerierte Quelle über `numbered` erstellt werden.

### Aktionen und Produktivität

Renderer enthält das sichtbare Fenster und mehrere Backlines. Wenn Sie klicken, lesen `Action::item`, um die Aufzeichnung nach der Sortierung oder Filterung zu bestimmen.

[Rust API](/api/rust/ffcrate/struct.Node.html#method.flash_list)
