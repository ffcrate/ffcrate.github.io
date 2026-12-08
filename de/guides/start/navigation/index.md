# Einen Mix öffnen und zur Suche zurückkehren

Verwende einen Navigationsstapel für den Zustand der Bildschirme und speichere Mixes anhand ihrer IDs.

[Quick Start Überblick](/de/guides/start/index.md)

## Hin- und zurücknavigieren {#run}

```sh
cargo run --locked --offline -p ffcrate-night-signal -- navigation
```

Suche nach `glass`, öffne Glass Tide und wähle `Save`. Wähle `Back` und prüfe, ob die Suchanfrage noch im Feld steht. Öffne `Saved` über die Tabs unten am Smartphone oder über die Kopfzeile im breiten Fenster. Glass Tide sollte in der Liste stehen.

## Route aus dem Titeldatensatz erstellen {#stack}

Die Karte sendet die Mix-ID. Die Szene sucht den Eintrag im Katalog und legt eine Route wie `track/glass` auf den Stapel. `NavigationStack::render` rendert den aktiven Bildschirm. Das Suchfeld bezieht seinen Scope-Schlüssel aus dem Stapeleintrag des Katalogs.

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

## Mix anhand seiner ID speichern {#instance}

Ein Stapelschlüssel steht für einen einzelnen Besuch auf einem Bildschirm. Speichere den Merker im Fenstermodell unter der Mix-ID. Beim nächsten Besuch erscheint derselbe Status. Das Beispiel hält die Liste im Speicher. Für den nächsten Start kannst du die IDs in einer Datei oder Datenbank ablegen. [Navigation](/de/libraries/routing/) · [Lagerung](/de/libraries/storage-options/)

## Mix aus der Liste entfernen {#exercise}

Öffne Glass Tide aus `Saved` und entferne den Mix. Gehe zurück. Die Liste der gespeicherten Mixes sollte leer sein. Wähle `Discover` und prüfe, ob im Suchfeld noch `glass` steht.
