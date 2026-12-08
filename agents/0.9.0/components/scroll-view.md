# ScrollView

Scroll a group of children and keep the position while the container stays mounted.

Platforms - macOS, Windows and the web.

[Storybook Controls](/playground/components/scroll-view/) · [Built-in example](/playground/embed/components/scroll-view/)

## JSX

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>, entries: Vec<Node>) -> Node {
    let list = cx.action("entries");
    view! { <ScrollView key={list} height={220.0}>{entries}</ScrollView> }
}
```

## Example

```rust
use ffcrate::{Node, hooks::Scope, view};

fn scroll_view(_cx: &mut Scope<'_>) -> Node {
    let rows: Vec<_> = (1..=60)
        .map(|i| view! { <Text text={format!("Entry {i:02}")} height={25.0}/> })
        .collect();
    view! {
        <ScrollView class="p-2 bg-surface" key={10} height={159.0} gap={7.0}>
            {rows}
        </ScrollView>
    }
}
```

## Methods

- `key` (`u64`) — Scrolling area identifier.
- `height / flex` (`f32`) — Limits the size of the scroll window.
- `on_scroll_end` (`u64`) — ScrollEnd's action in a native renderer. It can come at the first render if all the content fits.

### Size of area

Set `height` or separate `flex(1.0)` in a container with a limited height. The stripes may have different height and any interactive subsidiary nodes.

### Render and re-render

Use a stable `key`, so that the spin position experiences the scene update. For hundreds of single-type lines of fixed height, use FlashList or VirtualRows.

### Inertia on the sensor screen

In the profiles iOS and Android stretch the list inside the overlay and quickly release it. iOS pulls the content to the end and smoothly returns it. Profile Android 12+ stretches the content to the border.

[Rust API](/api/rust/ffcrate/struct.Node.html#method.scroll_view)
