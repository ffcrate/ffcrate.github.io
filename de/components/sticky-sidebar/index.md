# StickySidebar

Halte die Seitenleiste beim Scrollen am Rand des Viewports.

Plattformen - macOS, Windows und das Web.

[Storybook-Steuerungen](/playground/components/sticky-sidebar/) · [Eingebautes Beispiel](/playground/embed/components/sticky-sidebar/)

## JSX

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>, filters: Node, results: Node) -> Node {
    view! {
        <Row class="gap-4">
            <StickySidebar key={cx.action("filters")} width={180.0} spacing={(12.0, 12.0)}>
                {filters}
            </StickySidebar>
            <View class="flex-1">{results}</View>
        </Row>
    }
}
```

## Beispiel

```rust
use ffcrate::{Node, hooks::Scope, view};

fn sticky_sidebar(cx: &mut Scope<'_>) -> Node {
    let count = knob(cx, "sticky-sidebar", "rows")
        .parse::<u16>()
        .unwrap_or(18);
    let height = knob(cx, "sticky-sidebar", "height")
        .parse::<f32>()
        .unwrap_or(210.0);
    let filters: Vec<_> = (1..=9)
        .map(|i| view! { <Text text={format!("Filter {i}")} height={20.0}/> })
        .collect();
    let results: Vec<_> = (1..=count)
        .map(|i| view! { <Text text={format!("Entry {i}")} height={28.0}/> })
        .collect();
    view! {
        <ScrollView key={11} height={height}>
            <Row gap={10.0}>
                <StickySidebar key={12} spacing={(6.0, 6.0)} width={103.0}>
                    <View class="p-2 bg-control" gap={6.0}>{filters}</View>
                </StickySidebar>
                <View class="flex-1 gap-2">{results}</View>
            </Row>
        </ScrollView>
    }
}
```

## Methoden

- `new` ( `(u64, impl Into<Node>)` ) - Stabile Nicht-Null-Schlüssel und beliebige Panel-Inhalte.
- `spacing` ( `(f32, f32)` ) - Abfahrten von den oberen und unteren Rändern des sichtbaren Scrollbereichs.
- `Node::width` ( `f32` ) - Panelbreite nach Konvertierung in Node.

### Gesamtschrollen mit Ergebnissen

Schieben Sie das Magazin nach unten in die unteren Filter. Wenn Sie das Magazin abschrecken, bewegt sich das Panel sofort mit dem Magazin zusammen, bis es oben festgelegt wird. Am Ende des Magazins führt das Panel die Grenze der Sektion zusammen.

### Kurz und langes Panel

Aktivieren Sie die kompakten Filter, um Verhalten zu vergleichen. Stellen Sie das Seitenpanel in eine abgestreckte Zelle Row oder Grid mit Ergebnissen. Die Zellhöhe bestimmt den Bewegungsgrenzen.

[Rust API](/api/rust/ffcrate/struct.StickySidebar.html)
