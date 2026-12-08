# Bottom Sheet

Open a panel from the bottom with snap positions, scrollable content and keyboard handling.

Platforms - macOS, Windows, iOS, Android and the web.

[Storybook Controls](/playground/components/bottom-sheet/) · [Built-in example](/playground/embed/components/bottom-sheet/)

Libraries used are ffcrate-bottom-sheet.

## JSX

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn example(_cx: &mut Scope<'_>, sheet: &ffcrate_bottom_sheet::BottomSheet<'_>, state: ffcrate_bottom_sheet::State, size: ffcrate::Size, insets: ffcrate::Edges) -> Node {
    let panel = sheet.render(
        state, size, insets, Some(sheet.close_button("Close")),
        [view! { <Text text="Period" /> }], None,
    );
    view! {
        <View class="gap-2">
            <Button key={1} action={sheet.open_action()} label="Filters" />
            {panel}
        </View>
    }
}
```

## Example

```rust
use ffcrate::{GlobalId, Node, hooks::Scope, view};

fn bottom_sheet(cx: &mut Scope<'_>) -> Node {
    use ffcrate_bottom_sheet::{BottomSheet, Detent, State};
    let id = GlobalId::new(214_510);
    let sheet = BottomSheet::new(
        id,
        214_511,
        "Project filters",
        &[
            Detent::Points(175.0),
            Detent::Fraction(0.58),
            Detent::Fraction(0.94),
        ],
    );
    let state = State::load(cx.model(), cx.window(), id);
    let (size, insets) = super::geometry(cx.model(), cx.window());
    let panel = sheet.render(
        state,
        size,
        insets,
        Some(sheet.close_button("Close")),
        [view! { <Text text="Filter projects" /> }],
        None,
    );
    view! {
        <View gap={10.0}>
            <Button key={214_521} action={sheet.open_action()} label="Open sheet" />
            {panel}
        </View>
    }
}
```

## Methods

- `new` (`(GlobalId, u64, &str, &[Detent])`) — Panel identifier, range of actions, available name and position.
- `render` (`(State, Size, Edges, Option<Node>, impl IntoIterator<Item = Node>, Option<Node>)`) — Collects a panel with a hat, a list and a basement.
- `update` (`(&mut State, &Action, Size, Edges)`) — Processes drag and drop and returns the typed event.
- `mode` (`Mode`) — Modal or permanently available layer.
- `dismiss_on_backdrop / dismiss_on_drag / dismiss_on_escape` (`bool`) — Configures the reasons for closure independently.
- `sequential` (`bool`) — Limits the swipe to a neighboring position.

### Panel positions

Set Detent::Points or Detent::Fraction in ascending order. State stores the index. Select a position via snap_to or drag the pen.

### Keyboard and scrolling

The panel rises above the keyboard, and the contents are scrolled between the fixed cap and the basement, and after hiding the keyboard, the panel returns to the selected position.

### Modal regime and events

Mode::Modal keeps the focus inside the panel.Mode::Persistent lets you interact with the screen.Change::Dismissed reports that it has closed the panel.

[Rust API](/api/rust/ffcrate_bottom_sheet/struct.BottomSheet.html)
