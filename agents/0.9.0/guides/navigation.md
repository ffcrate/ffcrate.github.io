# Open a mix and return to your search

Use a navigation stack for screen state and the mix ID to track which mixes are saved.

[Quick start overview](/guides/start/index.md)

## Make a round trip {#run}

```sh
cargo run --locked --offline -p ffcrate-night-signal -- navigation
```

Search for `glass`, open Glass Tide and choose `Save`. Use `Back` and check that the query is still there. Open `Saved` from the phone's bottom tabs or the wide window's header. Glass Tide should be in the list.

## Build the route from the record {#stack}

The card sends the mix ID. The scene looks it up in the catalog and pushes a route such as `track/glass`. `NavigationStack::render` renders the active screen. The search field takes its scope key from the library's stack entry.

```rust src/lib.rs
fn stack(model: &Model, window: u64) -> NavigationStack {
    NavigationStack::load(model, window, "night-signal", "discover")
}

fn navigate(model: &mut Model, action: &Action, stack: &mut NavigationStack) -> bool {
    match action.id {
        DETAIL => {
            if let Some(track) = action.item.and_then(tracks::by_id) {
                stack.push(model, format!("track/{}", track.slug));
            }
        }
        LIBRARY if stack.current().route() != "saved" => {
            stack.push(model, "saved");
        }
        HOME => {
            stack.pop_to_root(model);
        }
        BACK => {
            stack.pop(model);
        }
        SAVE => {
            if let Some(track) = action.item.and_then(tracks::by_id) {
                let key = saved_key(action.window, track);
                let next = if model.get(&key) == "yes" { "" } else { "yes" };
                model.set(key, next);
            }
        }
        _ => return false,
    }
    true
}
```

## Save by mix ID {#instance}

A stack key identifies one visit to a screen. Store the saved flag under the mix ID in the window model, so a second visit sees the same flag. This example keeps the list in memory. To restore it at launch, save the mix IDs to a file or database. [Navigation](/libraries/routing/) · [Storage](/libraries/storage-options/)

## Remove the saved mix {#exercise}

Open Glass Tide from `Saved` and remove it. Go back. The saved library should be empty. Choose `Discover` and confirm that the search still says `glass`.
