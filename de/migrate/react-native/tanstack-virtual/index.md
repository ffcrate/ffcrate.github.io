# TanStack Virtuell FFCrate

Bibliothek · Teilabdeckung

7.226 GitHub-Sterne bei 2026-12-04. [Indikatorquelle](https://github.com/TanStack/virtual)

## API-Zuordnung

| Im Originalentwurf | Im FFCrate |
| --- | --- |
| `useVirtualizer, estimateSize, measureElement` | VirtualRows, Liniengröße und Viewport |
| `scrollToIndex, getItemKey, scrollOffset` | FlashList, Key und Offset |

## Funktion portieren

Bewegen Sie stabile String-Tasten, Übertasten und Ankerposition. Verwenden Sie VirtualRows für die gleiche Höhe, beginnen Sie mit FlashList für einfache Einträge.

### Virtuelles Fenster und Messung

Speichern Sie den Overscan und die Größenschätzung, wo sie UX beeinflussen. Für variable Höhe bestätigen Sie die Messungen nach Änderung der Fenstergröße.

`virtual_rows.rs`

```rust
use ffcrate::{Node, hooks::Scope, view};

fn virtual_rows(_cx: &mut Scope<'_>) -> Node {
    let rows: Vec<_> = (1..=40)
        .map(|i| {
            view! {
                <Row padding={6.0} gap={14.0}>
                    <Text text={format!("Entry {i:02}")}/>
                    <Text text={format!("{} items", 300 + i * 8)}/>
                </Row>
            }
        })
        .collect();
    view! { <VirtualRows key={14} height={161.0} row_height={32.0} overscan={3}>{rows}</VirtualRows> }
}
```

**Änderungen überprüfen**

Vergleichen Sie die schnelle Scrollliste der variablen Höhen.

[Referenz zum Beispiel](/de/components/virtual-rows/)

### Anker und Software Scrollen

Verknüpfen Sie den Index mit der aktuellen Stichprobe. Wenn oben eingefügt, stellen Sie die Position auf der ID und der relativen Verzerrung wieder her.

`flash_list.rs`

```rust
use ffcrate::{FlashItem, Node, hooks::Scope, view};

fn flash_list(_cx: &mut Scope<'_>) -> Node {
    let items = (1..=50).map(|i| FlashItem::new(i, format!("Project {i:02}"), "Design"));
    view! { <FlashList key={13} height={160.0} row_height={38.0} overscan={2} items={items}/> }
}
```

**Änderungen überprüfen**

Filtern Sie die Hälfte der Liste, gehen Sie zurück zum vorherigen Datensatz.

[Referenz zum Beispiel](/de/components/flash-list/)

## Ergebnis prüfen

Legen Sie die Linien über dem sichtbaren Bereich ein und messen Sie den Scrollsprung. Wiederholen Sie mit mehreren Reihenhöhen.

## Was FFCrate unterstützt

Wenn der ursprüngliche Virtualizer willkürliche Elemente misst, übertragen Sie die Messregeln und verrechnen Sie sie separat.

[FFCrate-Dokumentation](/de/libraries/layout/) · [Primärquelle](https://tanstack.com/virtual/latest)
