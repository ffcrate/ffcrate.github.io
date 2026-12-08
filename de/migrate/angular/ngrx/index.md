# NgRx → FFCrate

Bibliothek · Teilabdeckung

8.339 GitHub-Sterne bei 2026-12-04. [Indikatorquelle](https://github.com/ngrx/platform)

## API-Zuordnung

| Im Originalentwurf | Im FFCrate |
| --- | --- |
| `createReducer, createSelector, store.dispatch` | Type Message, Reduce und Memotion |
| `createEffect, EntityAdapter, ofType` | Befehl, Relevanz der Abfrage und Index |

## Funktion portieren

Aktion → Reducer → Selector und Effekt-Nebenwirkungen betonen. Aktionswiederholung speichern, Abonnements auf berechenbare Bilder übertragen, IO-Ausführung hinter dem Dienst platzieren.

### Speichern, Aktionen und Wählen

Planen Sie die Übergänge und die Normalisierung neu, lassen Sie die Selektoren sauber und memoize nur die teuren.

`typed_state.rs`

```rust
#[derive(Clone, Debug, Default, PartialEq, Eq)]
struct Orders {
    selected: Option<u64>,
}

enum Message {
    Select(u64),
    Leave,
}

fn reduce(state: &mut Orders, message: Message) {
    state.selected = match message {
        Message::Select(id) => Some(id),
        Message::Leave => None,
    };
}
```

**Änderungen überprüfen**

Führen Sie das Transkript der Eingabeaktionen aus und vergleichen Sie das Ergebnis.

### Auswirkungen, Entität und Fehlerverarbeitung

Legen Sie den IO an ein bestimmtes Ereignis und die ID an. Behalten Sie den Sammelschlüssel und den Netzwerkoperationsfehler in einem separaten Zweig des Modells.

`query_result.rs`

```rust
#[derive(Default)]
struct Query<T> {
    active: u64,
    result: Option<Result<T, String>>,
}

impl<T> Query<T> {
    fn start(&mut self) -> u64 {
        self.active += 1;
        self.active
    }

    fn finish(&mut self, ticket: u64, result: Result<T, String>) -> bool {
        if self.active != ticket {
            return false;
        }
        self.result = Some(result);
        true
    }
}
```

**Änderungen überprüfen**

Überprüfen Sie die Stornierung des vorherigen Downloads und das Fehlen einer doppelten Sammlung.

## Ergebnis prüfen

Wiedergabe von Aktionsprotokollen, Abbrechen des Effekts und Aktualisieren eines der verschachtelten Bereiche.

## Was FFCrate unterstützt

NgRx-Code-Generierung, Integrationseffekte und Speicher-Devtools sind nicht portabel, verwenden Sie DevTools FFCrate für den Stufenzustand.

[FFCrate-Dokumentation](/de/libraries/hooks/) · [Primärquelle](https://ngrx.io/guide/store)
