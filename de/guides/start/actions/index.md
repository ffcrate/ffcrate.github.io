# Mixes nach Stimmung filtern

Sende die ausgewählte Stimmung von einer eigenen Schaltfläche an die Szene und zeige die passenden Mixes an.

[Quick Start Überblick](/de/guides/start/index.md)

## Filter ausprobieren {#run}

```sh
cargo run --locked --offline -p ffcrate-night-signal -- actions
```

Wähle `Focus` für Relay at Dusk und Blue Hour und `Unwind` für Glass Tide. Mit `All` erscheinen wieder alle drei Karten. Der hervorgehobene Mix bleibt stehen.

## Den Schaltflächen eine gemeinsame Aktions-ID geben {#dispatch}

`<Pressable>` übernimmt Aktivierung, Hover und Tastaturfokus. Die Klassen bestimmen Form und Welleneffekt der Filtertaste. Die Eigenschaft `selected` folgt dem aktiven Filter, beide Farben kommen aus der Palette der App. Gib den drei Tasten dieselbe Aktions-ID und je einen anderen Wert für `action_item`. Die Szene empfängt `ActionKind::ItemPress` mit der Auswahl.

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

## Anzahl und Liste abgleichen {#derived}

Speichere die gewählte Stimmung im Fenstermodell. Rufe in der Ansicht `matching_tracks` mit dieser Stimmung auf. Verwende das Ergebnis für die Karten und die Anzahl in der Überschrift.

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

Starte das Fenster mit vorausgewähltem `Unwind`. Setze den Anfangswert im Modell, oder ändere den Standard in `mood` und speichere für `All` einen eigenen Wert. Beim Start sollte eine Karte erscheinen. `All` sollte weiterhin drei zeigen.
