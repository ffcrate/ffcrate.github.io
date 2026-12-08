# Suche, Navigation und Wiedergabe testen

Führe die Szene mit Testkit aus und prüfe anschließend Ton und Tastatureingabe in der laufenden App.

[Überprüfung und Schiffsübersicht](/de/guides/ship/index.md)

## Führen Sie die Verhaltenstests durch {#run}

```sh
cargo test --locked --offline -p ffcrate-night-signal --test listening_flow
```

Die Tests suchen nach Interpret, speichern einen Mix und prüfen, ob die Suchanfrage beim Zurückgehen erhalten bleibt. Ein Test in Smartphone-Größe prüft den Zugang zum Player. Der Wiedergabetest liefert nach dem Trackwechsel eine alte Statusmeldung und prüft, ob der neue Track ausgewählt bleibt.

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

## Verwenden Sie die Tastatur {#keyboard}

Gehe in der fertigen App mit Tab und Enter zu `Search tracks`, filtere die Liste und öffne und speichere einen Mix. Wähle `Back`. Prüfe, ob die Suchanfrage erhalten bleibt und der nächste Fokus sichtbar ist. Wechsle von `Saved` per Tab zu den Player-Schaltflächen. [Testkit](/de/api/#ffcrate-testkit) · [WCAG-Hinweise zur Tastaturbedienung](https://www.w3.org/WAI/WCAG22/Understanding/keyboard.html)

## Auf dem Zielgerät anhören {#audio}

Spiele Relay at Dusk in der Desktop-App oder Browser-Vorschau ab. Prüfe, ob der Ton einsetzt und die Zeit weiterläuft. Pausiere, höre nach, ob der Ton stoppt, und wechsle dann zum nächsten Mix. Damit prüfst du zusätzlich zur Szene den Decoder und die Audioausgabe des Geräts. [DevTools](/de/libraries/devtools/)
