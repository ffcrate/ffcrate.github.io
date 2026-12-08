# Gorhom Bottom Sheet → FFCrate

Library · Partial coverage

9,113 GitHub stars at 2026-12-04. [Source of indicator](https://github.com/gorhom/react-native-bottom-sheet)

## API mapping

| In the original draft | In the FFCrate |
| --- | --- |
| `BottomSheet, snapPoints, enableDynamicSizing` | BottomSheet, Layer, Content Measurement |
| `BottomSheetTextInput, BottomSheetScrollView` | `KeyboardStickyView, GestureDetector` |

## Port the feature

Move snap points, modal background and scroll container to ffcrate-bottom-sheet or Dialog for a simple script. explicitly set drag ownership and keyboard behavior.

### Built-in layer and snap points

Describe the permitted positions, maximum size and placement for the safe area. Store the opening in the home screen model.

`bottom_sheet.rs`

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

**Check your changes**

Check out short and long content in both orientations.

[Example reference](/components/bottom-sheet/)

### Keyboard and nested scrolling

Determine the priority of the vertical scrolling and drag sheet and one owner of the keyboard lift.

`keyboard.rs`

```rust
use ffcrate::{KeyboardChatScrollView, KeyboardStickyView, Node, view};

fn conversation(messages: impl IntoIterator<Item = Node>, draft: &str) -> Node {
    KeyboardChatScrollView::new(701, messages)
        .gap(6.0)
        .with_composer(KeyboardStickyView::new(
            view! { <Field key={702} action={703} label="Message" value={draft} /> },
        ))
        .into()
}
```

**Check your changes**

Slowly pull the list and then move the panel with the keyboard open.

## Verify the result

Check swipe, snap after fast movement, keyboard resize, dismiss and back on iOS and Android.

## What FFCrate supports

Complex interactions with nested gestures and non-standard snap points check separately.

[FFCrate documentation](/api/#ffcrate-bottom-sheet) · [Primary source](https://gorhom.dev/react-native-bottom-sheet/)
