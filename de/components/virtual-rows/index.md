# VirtualRows

Rendere den sichtbaren Bereich einer Liste mit fester Zeilenhöhe und eigener Zeilenansicht.

Plattformen - macOS, Windows und das Web.

[Storybook-Steuerungen](/playground/components/virtual-rows/) · [Eingebautes Beispiel](/playground/embed/components/virtual-rows/)

## JSX

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>, rows: Vec<Node>) -> Node {
    let key = cx.action("rows");
    view! { <VirtualRows key={key} row_height={42.0} overscan={4}>{rows}</VirtualRows> }
}
```

## Beispiel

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

## Methoden

- `row_height` ( `f32` ) - Feste Zeichenfolge entlang der Scrollachse.
- `overscan` ( `usize` ) - Eine Reserve von Zeilen vor und nach dem sichtbaren Bereich.
- `children` ( `Iterable<Node>` ) - Markierung jeder Zeile.

### Eigene Inhalte von Linien

Übertragen Sie über `children` kompakte Karten, Zellen oder Knoten. Stellen Sie `row_height` mit dem höchsten Inhalt, damit die nahe gelegenen Zeilen den gleichen Schritt halten.

### Grenzen der Virtualisierung

Die Szene übermittelt das Holz aller Zeilen. Die Abschaltung und die Abschaltung werden für sichtbare Zeilen und Lagerungen durchgeführt. Die Schlüssel der interaktiven Knoten ziehen Sie aus dem Registrierungs-ID heraus.

[Rust API](/api/rust/ffcrate/struct.Node.html#method.virtual_rows)
