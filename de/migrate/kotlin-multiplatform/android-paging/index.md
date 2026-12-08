# AndroidX Paging FFCrate

Bibliothek · Teilabdeckung

## API-Zuordnung

| Im Originalentwurf | Im FFCrate |
| --- | --- |
| `PagingSource, Flow<PagingData>, LoadState` | Request Key, pending und result |
| `LazyPagingItems, itemKey, placeholders` | VirtualRows, Record Key, Skelett |

## Funktion portieren

Trennen Sie den PagingSource-Schlüssel und den RemoteMediator von der Liste. Posten Sie den Seitenstatus, Fehler und stabile IDs in die Szene und zeigen Sie heruntergeladene FlashList-Strings an.

### Page Key und LoadState

Speichern Sie remoteKey, Seitengröße und separate Aktualisierungs-/Anhangfehler. Deduplizierung von überlappenden Seiten nach Eintrags-ID.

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

Fügen Sie eine doppelte Seite hinzu und wiederholen Sie den Nachfehler.

### Faule Gegenstände und Anker

Platzhalter und registrierte Datensätze separat modellieren, den Anker nach ID speichern, wenn prepend Indexe ändert.

`virtual_rows.rs`

```rust
use ffcrate::{Node, hooks::Scope, view};

fn virtual_rows(_cx: &mut Scope<'_>) -> Node {
    let rows: Vec<_> = (1..=40)
        .map(|i| {
            view! {
                <Row padding={6.0} gap={14.0}>
                    <Text text={format!("Entry {i:02}")}/>
                    <Text text={format!("{} items", 300 + i * 8)}/>
                </Row>
            }
        })
        .collect();
    view! { <VirtualRows key={14} height={161.0} row_height={32.0} overscan={3}>{rows}</VirtualRows> }
}
```

**Änderungen überprüfen**

Testen Sie vor dem Scrollen, wenn Sie langsam laden.

[Referenz zum Beispiel](/de/components/virtual-rows/)

## Ergebnis prüfen

Wiederholen Sie die Aktualisierung nach dem erneuten Verbinden, gehen Sie dem vorherigen Schlüssel voraus und wiederholen Sie nach dem fehlgeschlagenen Anhängen.

## Was FFCrate unterstützt

Die Virtualisierung ist vorhanden. Paging-Orchestrierung, Abbruch zwischen den Fragen und das Schreiben lokaler Datenbanken bleiben gültig.

[FFCrate-Dokumentation](/de/libraries/layout/) · [Primärquelle](https://developer.android.com/topic/libraries/architecture/paging/v3-overview)
