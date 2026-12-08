# Karte aus einem Mix erstellen

Verwende denselben Katalogeintrag für Titel, Cover und Schlüssel einer Karte. Passe die Cover an breite und schmale Fenster an.

[Quick Start Überblick](/de/guides/start/index.md)

## Katalog öffnen {#data}

```sh
cargo run --locked --offline -p ffcrate-night-signal -- components
```

Relay at Dusk erscheint im hervorgehobenen Bereich und im Katalog darunter. Beide lesen aus `TRACKS`. Ein Eintrag enthält Titel, Interpret, Stimmung und Cover eines Mixes.

```rust src/tracks.rs
pub(crate) const TRACKS: [Track; 3] = [
    Track {
        id: 1,
        slug: "relay",
        title: "Relay at Dusk",
        artist: "Signal Atlas",
        mood: Mood::Focus,
        seconds: 18,
        description: "Slow pulses from the edge of the desert.",
        art_description: "A radio telescope against a copper desert sunset",
    },
    Track {
        id: 2,
        slug: "glass",
        title: "Glass Tide",
        artist: "Low Current",
        mood: Mood::Unwind,
        seconds: 16,
        description: "Soft keys and a slow current for the end of the day.",
        art_description: "A green glass slab standing in still ocean water",
    },
    Track {
        id: 3,
        slug: "blue",
        title: "Blue Hour",
        artist: "Last Platform",
        mood: Mood::Focus,
        seconds: 20,
        description: "A steady arpeggio under the lights of an empty bridge.",
        art_description: "A blue footbridge lit by amber lamps in fog",
    },
];
```

## Cover zuschneiden {#row}

Gib dem Bild einen Rahmen und setze `ImageFit::Cover`. Es füllt den Rahmen ohne Verzerrung, dabei können Ränder wegfallen. Setze `clip_children` am abgerundeten Elternelement, damit das Cover dessen Ecken folgt. Gib dem großen Cover einen zugänglichen Namen. Auf der Karte steht der Titel des Mixes bereits neben dem Bild.

```rust src/artwork.rs
pub(crate) fn cover(app: &NightSignal, track: &Track, height: f32, describe: bool) -> Node {
    let description = if describe { track.art_description } else { "" };
    view! {
        <View height={height} radius={11.0} background={TILE} clip_children>
            <Image src={app.asset(track, "jpg")} fit={ImageFit::Cover} height={height} accessible_name={description} />
        </View>
    }
}
```

## Karte aus einem Eintrag bauen {#keys}

Verwende die Mix-ID als Kartenschlüssel. So behält eine Karte ihre Identität, wenn andere aus der Liste verschwinden. Ab 630 logischen Punkten stehen die Karten in drei gleich breiten Spalten. In einem schmaleren Fenster stehen Cover und Titel nebeneinander in einer Zeile.

```rust src/browse.rs
fn card(app: &NightSignal, track: &Track, wide: bool) -> Node {
    let key = 300 + track.id;
    let art = if wide {
        cover(app, track, 80.0, false)
    } else {
        view! { <Image class="rounded-xl" width={49.0} height={49.0}
        src={app.asset(track, "jpg")} fit={ImageFit::Cover} /> }
    };
    let artist = format!("{} · {}", track.artist, track.mood.label());
    let arrow = (app.lesson >= Lesson::Navigation).then(|| Glyph::Open.paint(SUBTLE));
    let metadata = view! {
        <Row class="items-center gap-1" flex={if wide { 0.0 } else { 1.0 }}>
            <View class="flex-1" gap={3.0}>
                <Text class="font-bold" text={track.title} font_size={15.0} color={PAPER} />
                <Text class="text-xs" text={artist} color={SUBTLE} />
            </View>
            {arrow}
        </Row>
    };
    let direction = if wide {
        Direction::Column
    } else {
        Direction::Row
    };
    let align = if wide { Align::Stretch } else { Align::Center };
    if app.lesson >= Lesson::Navigation {
        view! {
            <Pressable class="p-2 gap-2 justify-center ripple" key={key} action={DETAIL}
                action_item={track.id} accessible_name={format!("Open {}", track.title)}
                direction={direction} align={align} background={TILE} radius={11.0}>
                {art}
                {metadata}
            </Pressable>
        }
    } else {
        view! {
            <View class="p-2 gap-2" key={key} semantic={Semantic::ListItem}
                direction={direction} align={align} background={TILE} radius={11.0}>
                {art}
                {metadata}
            </View>
        }
    }
}
```

Tausche Glass Tide und Blue Hour in `TRACKS`. Starte erneut und prüfe in beiden Layouts, ob zu jedem Titel das richtige Cover erscheint. [Layout und Gestaltung](/de/guides/styling/)
