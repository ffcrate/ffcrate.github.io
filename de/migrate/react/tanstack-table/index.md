# TanStack Tisch FFCrate

Bibliothek · Teilabdeckung

28.706 GitHub-Sterne bei 2026-12-04. [Indikatorquelle](https://github.com/TanStack/table)

## API-Zuordnung

| Im Originalentwurf | Im FFCrate |
| --- | --- |
| `useReactTable, columnDefs, getCoreRowModel` | ffcrate-table, Diagramm und Filterzustand |
| `getRowId, rowSelection, pagination` | Schreibtaste, Linienprojektion und VirtualRows |

## Funktion portieren

Spaltendefinitionen, Zeilen-ID, Filter, Sortieren und Paginieren aus dem Headless-Zeilenmodell entfernen, getippte Zeilen an den ffcrate-table senden und den Zustandsfilter zu einem Teil der Route/des Modells machen.

### Spalten, Zeilenmodell und Filter

Both schemas expose an Order column and a Title column, use the order ID as the row key and derive display cells before drawing.

**Исходная интеграция**

```tsx
const table = useReactTable({
  data: orders,
  columns: [{ accessorKey: "id", header: "Order" }, { accessorKey: "title", header: "Title" }],
  getRowId: order => String(order.id),
  getCoreRowModel: getCoreRowModel(),
});
```

**API FFCrate для переноса**

`order_columns.rs`

```rust
const COLUMNS: [&str; 2] = ["Order", "Title"];

fn order_cells(id: u64, title: &str) -> (u64, [String; 2]) {
    (id, [id.to_string(), title.to_owned()])
}
```

**Änderungen überprüfen**

Give two orders the same title. Confirm that their row keys remain distinct.

### Kontrollierter Zustand, Auswahl und Virtualisierung

Bestimmen Sie, ob der Server oder die Benutzeroberfläche sortiert und filtert. Speichern Sie die Auswahl nach Schlüssel, nicht den Index der aktuellen Seite.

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

Ändern Sie die Seite und gehen Sie zurück zum ausgewählten Eintrag.

[Referenz zum Beispiel](/de/components/virtual-rows/)

## Ergebnis prüfen

Überprüfen Sie die Sortierung nach dem Filter, Seitenwechsel, berechenbare Spalten und den Fokus des bearbeiteten Strings.

## Was FFCrate unterstützt

Der ffcrate-table verfügt über Filter und Spalten. Linienbäume, Gruppierungen und Spaltenpinning hängen von der Implementierung des Bildschirms ab.

[FFCrate-Dokumentation](/de/libraries/table/) · [Primärquelle](https://tanstack.com/table/latest)
