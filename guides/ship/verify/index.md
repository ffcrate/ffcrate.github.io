# Test search, navigation and playback

Run the scene with Testkit, then check sound and keyboard input in the running app.

[Verify and ship overview](/guides/ship/index.md)

## Run the behavior tests {#run}

```sh
cargo test --locked --offline -p ffcrate-night-signal --test listening_flow
```

The tests search by artist, save a mix and check that going back preserves the query. A phone-sized fixture checks that the player remains reachable. The playback test delivers an old status reply after switching tracks and verifies that the new track stays selected.

```rust tests/listening_flow.rs
#[test]
fn keeps_the_query_on_back_and_saves_the_correct_mix() {
    let mut app = host(Lesson::Playback, 850.0, 680.0);
    search(&mut app, "glass");
    press(&mut app, "Open Glass Tide");
    press(&mut app, "Save mix");
    press(&mut app, "Go back");
    let field = app
        .find(AccessibleRole::TextField, "Search tracks")
        .unwrap();
    assert_eq!(field.value, "glass");
    press(&mut app, "Saved");
    assert!(app.find(AccessibleRole::Button, "Open Glass Tide").is_ok());
    assert!(app.find(AccessibleRole::Button, "Open Blue Hour").is_err());
}
```

## Use the keyboard {#keyboard}

In the finished app, use Tab and Enter to reach `Search tracks`, filter the list, open a mix and save it. Choose `Back` and check that the query remains and the next tab stop is visible. From `Saved`, tab to the player buttons. [Testkit](/api/#ffcrate-testkit) · [WCAG keyboard guidance](https://www.w3.org/WAI/WCAG22/Understanding/keyboard.html)

## Listen on the target device {#audio}

Play Relay at Dusk in the desktop app or browser preview. Check that sound starts and elapsed time advances. Pause, confirm that sound stops, then switch to the next mix. This exercises the device's decoder and audio output as well as the scene. [DevTools](/libraries/devtools/)
