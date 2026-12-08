# FlashList: FFCrate

Bibliothek · Kann umgezogen werden

7.260 GitHub Sterne bei 2026-12-04. [Indikatorquelle](https://github.com/Shopify/flash-list)

## API-Zuordnung

| Im Originalentwurf | Im FFCrate |
| --- | --- |
| `FlashList, renderItem, keyExtractor` | FlashList:::new und Schlüssel zu Daten |
| `getItemType, estimated sizes, maintainVisibleContentPosition` | VirtualRows, Mess- und Wiederherstellungsanker |

## Funktion portieren

Element-IDs, String-Typen und geschätzte Größe verschieben. Beginnen Sie mit FlashList, überprüfen Sie VirtualRows, wenn Sie eine variable Höhe benötigen, und halten Sie das Bearbeitungsmodell auf der String-Taste.

### Daten, Schlüssel und Leitungstyp

Speichern Sie die ID und die Art und Weise, wie Sie die Zeilen messen, halten Sie die visuellen Zustände fest.

`flash_list.rs`

```rust
use ffcrate::{FlashItem, Node, hooks::Scope, view};

fn flash_list(_cx: &mut Scope<'_>) -> Node {
    let items = (1..=50).map(|i| FlashItem::new(i, format!("Project {i:02}"), "Design"));
    view! { <FlashList key={13} height={160.0} row_height={38.0} overscan={2} items={items}/> }
}
```

**Änderungen überprüfen**

Blättern Sie durch die gemischten Aufnahmen und ordnen Sie dann den Inhalt um.

[Referenz zum Beispiel](/de/components/flash-list/)

### Listenhöhe und Anker

Wenn die Höhen unterschiedlich sind, ist die gemessene Version zu vergleichen.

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

Legen Sie den Datensatz über dem aktuellen ein, vergleichen Sie das Scrollen davor und danach.

[Referenz zum Beispiel](/de/components/virtual-rows/)

## Ergebnis prüfen

Messen Sie die lange Liste und Füllrate nach dem schnellen Fling, speichern Sie die Position beim Einfügen / Löschen der Linie von oben.

## Was FFCrate unterstützt

Slots und Verarbeitungsalgorithmus von FlashList React-Elementen sind nicht portabel.

[FFCrate-Dokumentation](/de/components/flash-list/) · [Primärquelle](https://shopify.github.io/flash-list/)
