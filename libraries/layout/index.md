# Layout and lists

Arrange children with flex or grid. Use scrolling and virtualized rows for long lists.

Platforms — macOS · Windows · Web.

Choose a direction, gap and alignment on `View`. Use fixed and fractional tracks for a grid, or a stack to place children over one another.

`FlashList` and `VirtualRows` mount a range around the viewport. Give the scroll container a stable key and key each row by its record.

## Quick start

macOS or Windows · from the root of the repository

```sh
cargo run --locked --offline -p ffcrate-gallery
```

Open the Layout and compare fixed and flexible tracks. In the lists there is a rotating and virtualization.

## JSX

```rust
use ffcrate::{ColorRole, Node, Track, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let wide = use_state(|| true);
    let toggle = on_press(|e| wide.update(e, |value| !value));
    let columns = if *wide.get() {
        vec![Track::Pixels(108.0), Track::Fr(1.0)]
    } else {
        vec![Track::Fr(1.0)]
    };

    view! {
        <Column gap={12.0}>
            <Grid columns={columns} gap={8.0}>

                <Text text="Project Atlas" padding={9.0} radius={6.0} background_role={ColorRole::Control}/>
                <Text text="Design" padding={9.0} radius={6.0} background_role={ColorRole::Control}/>
                <Text text="Project Nova" padding={9.0} radius={6.0} background_role={ColorRole::Control}/>
                <Text text="Research" padding={9.0} radius={6.0} background_role={ColorRole::Control}/>
            </Grid>
            <Button key={toggle} action={toggle} label="Change column count"/>
        </Column>
    }
}
```

## Usage

```rust
use ffcrate::{ColorRole, Node, Track, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let wide = use_state(|| true);
    let toggle = on_press(|e| wide.update(e, |value| !value));
    let columns = if *wide.get() {
        vec![Track::Pixels(108.0), Track::Fr(1.0)]
    } else {
        vec![Track::Fr(1.0)]
    };

    view! {
        <Column gap={8.0}>
            <Grid columns={columns} gap={6.0}>
                <Text text="Plan" padding={9.0} radius={6.0} background_role={ColorRole::Control}/>
                <Text text="1,200 items" padding={9.0} radius={6.0} background_role={ColorRole::Control}/>
            </Grid>
            <Button key={toggle} action={toggle} label="Rebuild grid"/>
        </Column>
    }
}
```

## Rust API

### containers

- [`Node::row`](/api/rust/ffcrate/struct.Node.html#method.row) - Locates daughter nodes horizontally.
- [`Node::column`](/api/rust/ffcrate/struct.Node.html#method.column) - Locates daughter nodes vertically.
- [`Node::grid`](/api/rust/ffcrate/struct.Node.html#method.grid) Creates a grid with fixed and shared tracks.
- [`Node::stack`](/api/rust/ffcrate/struct.Node.html#method.stack) - Set the child elements in order.

### Screenshots and lists

- [`Node::scroll_view`](/api/rust/ffcrate/struct.Node.html#method.scroll_view) Scrolling the daughter tree in a limited area.
- [`Node::flash_list`](/api/rust/ffcrate/struct.Node.html#method.flash_list) Virtualizes FlashItem strings.
- [`Node::virtual_rows`](/api/rust/ffcrate/struct.Node.html#method.virtual_rows) Virtualizes its own nodes with a given string height.
- [`StickySidebar`](/api/rust/ffcrate/struct.StickySidebar.html) Holds a long panel in the visible part of its container.

### Types

- [`Track`](/api/rust/ffcrate/enum.Track.html) Specifies the track in logical pixels or fractions of free space.
- [`Align`](/api/rust/ffcrate/enum.Align.html) - Selects transverse axis alignment.
- [`FlashItem`](/api/rust/ffcrate/struct.FlashItem.html) Stores the ID, text and additional signature of the line.

## Limitations

- Set the key to the rotating nod and limit its height. For your own virtual lines, the chosen height must match their layout.
