# Build Night Signal

Build a music app with a searchable library, saved mixes and a player that keeps playing as you move between screens.

## Lessons

1. [Run the first window](/guides/start/first-window/index.md)

   Open Night Signal and see how a Rust scene supplies the contents of a native window.

2. [Build a card from a mix](/guides/start/components/index.md)

   Use the same catalog record for a mix's title, cover and card key. Fit the covers to wide and narrow windows.

3. [Filter mixes by mood](/guides/start/actions/index.md)

   Send the selected mood from a custom button to the scene and show only the matching mixes.

4. [Add search to the library](/guides/start/search/index.md)

   Keep the query in screen state and filter by both the query and the selected mood.

5. [Open a mix and return to your search](/guides/start/navigation/index.md)

   Use a navigation stack for screen state and the mix ID to track which mixes are saved.

6. [Keep the player running between screens](/guides/start/playback/index.md)

   Control an audio player through the host, show its position and keep it mounted while the screens above it change.

## Try the finished app {#result}

Choose `Listen now` to play Relay at Dusk. While it plays, select `Unwind`, open Glass Tide and choose `Save`. Open `Saved` to see Glass Tide. Relay at Dusk should still be playing. In the phone preview, drag the mini player up to reveal the timeline and playback controls.

## How to follow the course {#how-to-follow}

Start with the first lesson. Each checkpoint runs on its own from the same example in `examples/night-signal`. You will use `ffcrate::view!` for the interface and Rust for the app state, actions and requests to the host. The three audio clips and their covers are included.

You can try each checkpoint in your browser. To run it locally, install Rust and the native build tools for macOS or Windows. [Install Rust](https://www.rust-lang.org/tools/install)

## After the last lesson {#next}

Run the keyboard and accessibility tests, build the desktop app and export a page you can serve over HTTP. [Verify and ship Night Signal](/guides/ship/)

Build Field Notes to download a file, restore a draft after closing the app and handle a declined permission. [Build Field Notes](/guides/field-notes/)
