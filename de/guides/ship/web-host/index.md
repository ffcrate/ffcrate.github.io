# Ersten Bildschirm als HTML exportieren

Rendere dieselbe Rust-Szene als HTML und vergleiche die Datei mit einer interaktiven Sitzung im Browser.

[Überprüfung und Schiffsübersicht](/de/guides/ship/index.md)

## Exportieren Sie die ursprüngliche Ansicht {#export}

```sh
cargo run --locked --offline -p ffcrate-night-signal --no-default-features --features web --bin night-signal-html -- target/night-signal-web
```

Öffne `target/night-signal-web/index.html`. Der Export enthält die Cover unter `media/` und zeigt das anfängliche Desktop-Layout. Teste Suche und Wiedergabe im Browser-Zwischenstand. Dort läuft die Rust-Szene in Wasm und der Ton kommt über Web Audio. [Live Night Signal](/de/guides/start/playback/#preview)

## Rendern Sie die gemeinsame Szene {#scene}

`Dom::new` übernimmt denselben Knotenbaum wie der native Host. Die HTML-Datei enthält bereits Überschriften, benannte Felder, Bilder und Schaltflächen. In einer laufenden Sitzung wertet der Host die Szene bei eingehenden Aktionen erneut aus.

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

## Mit der interaktiven Version vergleichen {#hydrate}

Suche in der interaktiven Vorschau nach `glass` und starte einen Mix. Die Rust-Szene verarbeitet Suche und Navigation. Der Browser startet den Ton nach deinem Klick.

Verwende für HTML und Hydration einer interaktiven DOM-App dieselben Anfangsdaten, Routen und Schlüssel. Im Web Storybook kannst du einen DOM-Host mit vorgerenderten Seiten und Service Worker ausprobieren. [Web und statischer Export](/de/guides/web/) · [Web Storybook](/playground/)
