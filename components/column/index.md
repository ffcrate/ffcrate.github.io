# Column

Stack children vertically and set one gap for the column.

Platforms - macOS, Windows and the web.

[Storybook Controls](/playground/components/column/) · [Built-in example](/playground/embed/components/column/)

## JSX

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn example(_cx: &mut Scope<'_>) -> Node {
    view! {
        <View class="gap-2">
            <Text class="font-bold" text="Project" />
            <Text text="Printing site"/>
        </View>
    }
}
```

## Example

```rust
use ffcrate::{Align, ColorRole, Node, hooks::Scope, view};

fn column(_cx: &mut Scope<'_>) -> Node {
    view! {
        <Column align={Align::Center} gap={8.0}>
            <Text bold={true} text="Project Atlas"/>
            <Text text="Design review"/>
            <Text color_role={ColorRole::Positive} text="Report is ready"/>
        </Column>
    }
}
```

## Methods

- `gap` (`f32`) — Distance between daughter nodes in logical pixels.
- `align` (`Align`) — Transverse alignment of daughter nodes.
- `flex` (`f32`) — The share of free space that a node receives in the parent stream.

### Vertical flow

Collect the signature, input and indication field in one block. `gap` sets a gap between neighbors and `padding` leaves the fields on the edges of the entire column.

### Distribution of places

Apply `flex(1.0)` to the scrollable part of the column so it fills the space between the header and footer. Within a column, `Align` controls horizontal alignment.

[Rust API](/api/rust/ffcrate/struct.Node.html#method.column)
