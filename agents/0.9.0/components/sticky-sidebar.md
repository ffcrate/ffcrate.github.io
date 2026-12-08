# StickySidebar

Keep a sidebar aligned to the viewport edge while the surrounding content scrolls.

Platforms - macOS, Windows and the web.

[Storybook Controls](/playground/components/sticky-sidebar/) · [Built-in example](/playground/embed/components/sticky-sidebar/)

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

## Example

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

## Methods

- `new` (`(u64, impl Into<Node>)`) — Stable non-zero key and arbitrary panel contents.
- `spacing` (`(f32, f32)`) — Departures from the upper and lower edges of the visible scroll area.
- `Node::width` (`f32`) — Panel width after conversion to Node.

### Scroll with results

Turn the journal down to the lower filters. When you turn the panel immediately moves along with the journal until its top is fixed. At the end of the journal, the section boundaries lead the panel together.

### Short and long panel

Enter compact filters to compare behavior. Place the side panel in a stretched cell Row or Grid with results. The cell height sets the limit of movement.

[Rust API](/api/rust/ffcrate/struct.StickySidebar.html)
