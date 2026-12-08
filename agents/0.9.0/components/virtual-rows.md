# VirtualRows

Render the visible range of a fixed-height list with a custom row view.

Platforms - macOS, Windows and the web.

[Storybook Controls](/playground/components/virtual-rows/) · [Built-in example](/playground/embed/components/virtual-rows/)

## JSX

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>, rows: Vec<Node>) -> Node {
    let key = cx.action("rows");
    view! { <VirtualRows key={key} row_height={42.0} overscan={4}>{rows}</VirtualRows> }
}
```

## Example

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

## Methods

- `row_height` (`f32`) — Fixed string size along the scroll axis.
- `overscan` (`usize`) — A reserve of rows before and after the visible area.
- `children` (`Iterable<Node>`) — Marking of each line.

### The content of the line

Send through `children` compact cards, cells or buttons. Ask `row_height` with the highest content in mind so that the neighboring lines keep the same step.

### The limit of virtualization

The scene transmits the tree of all lines. The breakdown and negligence are performed for visible lines and stock. The keys of interactive nodes are taken out of the record ID.

[Rust API](/api/rust/ffcrate/struct.Node.html#method.virtual_rows)
