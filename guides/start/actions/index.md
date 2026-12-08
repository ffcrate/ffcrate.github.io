# Filter mixes by mood

Send the selected mood from a custom button to the scene and show only the matching mixes.

[Quick start overview](/guides/start/index.md)

## Try the filter {#run}

```sh
cargo run --locked --offline -p ffcrate-night-signal -- actions
```

Choose `Focus` to see Relay at Dusk and Blue Hour. Choose `Unwind` to see Glass Tide. `All` brings back all three cards. Filtering leaves the featured mix in place.

## Give the buttons one action ID {#dispatch}

`<Pressable>` handles activation, hover and keyboard focus. The class list defines the chip's shape and ripple. The `selected` prop follows the current filter and the two colors come from the listening room's palette. Give the three chips the same action ID and a different `action_item` each. The scene receives an `ActionKind::ItemPress` with the selected item.

```rust src/artwork.rs
pub(crate) fn chip(key: u64, action: u64, item: u64, name: &str, selected: bool) -> Node {
    let background = if selected { VIOLET } else { PANEL };
    let foreground = if selected { INK } else { PAPER };
    view! {
        <Pressable class="justify-center rounded-full ripple" key={key} action={action}
            action_item={item} accessible_name={name} selected={selected}
            height={36.0} padding_xy={(11.0, 0.0)} background={background}>
            <Text text={name} font_size={13.0} color={foreground} bold={selected} />
        </Pressable>
    }
}
```

## Keep the count and the list in sync {#derived}

Store the selected mood in the window model. In the view, call `matching_tracks` with that mood. Use the result for both the cards and the count in the heading.

```rust src/lib.rs
fn mood_key(window: u64) -> String {
    format!("signal:{window}:mood")
}

fn mood(model: &Model, window: u64) -> Option<Mood> {
    match model.get(&mood_key(window)) {
        "focus" => Some(Mood::Focus),
        "unwind" => Some(Mood::Unwind),
        _ => None,
    }
}

fn set_mood(model: &mut Model, action: &Action) {
    let value = match action.item {
        Some(1) => "focus",
        Some(2) => "unwind",
        _ => "",
    };
    model.set(mood_key(action.window), value);
}

fn matching_tracks(mood: Option<Mood>, query: &str) -> impl Iterator<Item = &'static Track> {
    let query = query.trim().to_ascii_lowercase();
    TRACKS.iter().filter(move |track| {
        mood.is_none_or(|value| track.mood == value)
            && (track.title.to_ascii_lowercase().contains(&query)
                || track.artist.to_ascii_lowercase().contains(&query))
    })
}
```

Try starting the window with `Unwind` selected. Set its initial model value, or change the default in `mood` and save an explicit value for `All`. On launch, the catalog should show one card. `All` should still show three.
