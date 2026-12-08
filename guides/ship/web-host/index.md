# Export the first screen to HTML

Render the same Rust scene to HTML and compare the file with a live session in the browser.

[Verify and ship overview](/guides/ship/index.md)

## Export the initial view {#export}

```sh
cargo run --locked --offline -p ffcrate-night-signal --no-default-features --features web --bin night-signal-html -- target/night-signal-web
```

Open `target/night-signal-web/index.html`. The export includes the covers in `media/` and shows the initial desktop layout. To try search and playback, open the browser checkpoint, which runs the Rust scene in Wasm and uses Web Audio. [Live Night Signal](/guides/start/playback/#preview)

## Render the shared scene {#scene}

`Dom::new` takes the same node tree as the native host. The exported HTML already contains headings, named fields, images and buttons. In a live session, the host evaluates the scene again as actions arrive.

```rust src/html.rs
let scene = NightSignal::new(Lesson::Playback, "media");
let mut model = Model::default();
let view = View {
    window: 1,
    route: "/".into(),
};
model.publish_viewport(
    view.window,
    ViewportSample::new(
        Dimensions::new(Extent::new(870.0, 670.0), 1.0),
        Orientation::default(),
    ),
);
let document = Dom::new(&scene.view(&model, &view));
```

## Compare with the interactive version {#hydrate}

In the live checkpoint, search for `glass` and start a mix. The Rust scene handles the query and navigation. The browser starts audio in response to your press.

For an interactive DOM app, use the same initial data, route and keys for rendering HTML and for hydration. Try the Web Storybook to see a DOM host with pre-rendered pages and a service worker. [Web and static export](/guides/web/) · [Web Storybook](/playground/)
