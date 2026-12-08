# Grid

Arrange content in a grid with fixed and proportional column widths.

Platforms - macOS, Windows and the web.

[Storybook Controls](/playground/components/grid/) · [Built-in example](/playground/embed/components/grid/)

## JSX

```rust
use ffcrate::{Node, Track, component, hooks::Scope, view};

#[component]
fn example(_cx: &mut Scope<'_>, cells: Vec<Node>) -> Node {
    view! {
        <Grid columns={[Track::Pixels(112.0), Track::Fr(1.0)]} gap={10.0}>{cells}</Grid>
    }
}
```

## Example

```rust
use ffcrate::{Node, Track, hooks::Scope, view};

fn grid(_cx: &mut Scope<'_>) -> Node {
    view! {
        <Grid columns={[Track::Pixels(112.0), Track::Fr(1.0)]} gap={10.0}>
            <Text text="Plan"/>
            <Text text="90 items"/>
            <Text text="Facts"/>
            <Text text="87 items"/>
        </Grid>
    }
}
```

## Methods

- `columns` (`Iterable<Track>`) — Specifies the size and number of columns.
- `Track::Pixels / Track::Fr` (`f32`) — Size in logical pixels or fraction of the remaining width.
- `gap` (`f32`) — The gap between cells and rows.

### Fixed and share columns

Separate the fixed width under the line number and give the rest to the description. The tricks `Fr(1.0)` and `Fr(2.0)` divide the remainder in proportion one to two.

### Highness of line

The sub-cells fill cells in order. The native renderer uses the height of the highest content in a line. For records with sorting and headlines, use Table.

[Rust API](/api/rust/ffcrate/struct.Node.html#method.grid)
