# Suche zum Katalog hinzufügen

Speichere die Suchanfrage im Zustand des Bildschirms und filtere nach Suchanfrage und Stimmung.

[Quick Start Überblick](/de/guides/start/index.md)

## Nach Titel oder Interpret suchen {#run}

```sh
cargo run --locked --offline -p ffcrate-night-signal -- search
```

Gib `current` ein, um Glass Tide über den Namen des Interpreten zu finden. Lass die Anfrage stehen und wähle `Focus`. Der Katalog zeigt keine Treffer. Leere das Feld, damit die beiden Focus-Mixes wieder erscheinen.

## Suchanfrage lesen und ändern {#state}

Use the short `use_state` und `on` calls inside `#[component]`. The `query` binding gives this screen its state key. The field displays the current value. In the `Change` handler, use `HookEvent` to store the edited text. The next view reads that text and the selected mood before filtering the catalog.

```rust src/browse.rs
#[component]
fn search_field(cx: &mut Scope<'_>) -> (Node, String) {
    let query = use_state(String::new);
    let search = on(ActionKind::Change, |event| {
        query.set(event, event.action.value.clone());
    });
    let value = query.get().clone();
    let field = view! {
        <Input key={search} action={search} accessible_name="Search tracks"
            placeholder="Search tracks or artists" text={&value} background={PANEL}
            border={BORDER} color={PAPER} font_size={13.0} radius={10.0} />
    };
    (field, value)
}

pub(crate) fn dispatch(
    model: &mut Model,
    action: &Action,
    commands: &mut Vec<WindowCommand>,
    key: u64,
) -> bool {
    Scope::dispatch(model, action, commands, key, |cx| search_field(cx).0)
}
```

## Denselben Schlüssel für Ansicht und Ereignisse verwenden {#scope}

Übergib denselben Scope-Schlüssel an `Scope::render` und `Scope::dispatch`. Dann aktualisiert der Handler genau den Zustandsplatz, aus dem das Feld liest. In der nächsten Lektion kommt der Schlüssel aus dem Navigationseintrag. Er bleibt gleich, wenn du einen Mix öffnest und wieder zurückgehst.

Filtere die drei Einträge direkt in der Ansicht. Miss bei einem größeren Katalog zuerst den Filteraufwand, bevor du `use_memo` hinzufügst. [Zustand und Wirkungen](/de/guides/hooks/) · [Alle Hooks](/de/libraries/hooks/#api)

## Suche auf die Beschreibung erweitern {#exercise}

Beziehe die Beschreibung des Mixes in `matching_tracks` ein. Suche nach `desert`. Relay at Dusk sollte erscheinen, weil das Wort in der Beschreibung vorkommt.
