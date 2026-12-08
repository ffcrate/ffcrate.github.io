# Slint Model / ModelRc → FFCrate

APIs und Standards · Teilabdeckung

## API-Zuordnung

| Im Originalentwurf | Im FFCrate |
| --- | --- |
| `ModelRc, VecModel, set_row_data` | Snapshot |
| `for model, ListView` | FlashList oder VirtualRows |

## Funktion portieren

Ersetzen Sie ModelRc durch eine Momentaufnahme von Daten und row_changed durch eine Nachricht an den Besitzer der Szene. Geben Sie explizit die Zeilen-ID an und wählen Sie FlashList oder VirtualRows.

### Modell, Updates und Schlüssel

Benachrichtigen Sie Verbraucher, wenn Sie das Modell ändern. Behalten Sie den Bearbeitungszustand auf dem Schlüssel, nicht den veränderlichen Index.

`use_sync_external_store.rs`

```rust
use ffcrate::{
    Node, component,
    hooks::{Scope, StoreSignal},
    view,
};
use std::cell::{Cell, RefCell};

thread_local! {
    static REVISION: Cell<u32> = const { Cell::new(0) };
    static LISTENER: RefCell<Option<StoreSignal>> = const { RefCell::new(None) };
}

// A single subscription for this example. Use a listener map for multiple mounts.
#[component]
fn status(cx: &mut Scope<'_>) -> Node {
    let revision = use_sync_external_store(
        (),
        |signal| {
            LISTENER.with_borrow_mut(|listener| *listener = Some(signal));
            Box::new(|| LISTENER.with_borrow_mut(|listener| *listener = None))
        },
        || REVISION.get(),
        || 0,
    );
    let refresh = on_press(|_| {
        REVISION.set(REVISION.get().saturating_add(1));
        LISTENER.with_borrow(|listener| {
            if let Some(signal) = listener {
                signal.notify();
            }
        });
    });
    view! { <Button action={refresh} label={format!("Revision {revision}")} /> }
}
```

**Änderungen überprüfen**

Fügen Sie die Zeile am Anfang ein, nachdem Sie die dritte bearbeitet haben.

[Referenz zum Beispiel](/de/libraries/hooks/#api)

### Repeater und Virtualisierung

Beschreiben Sie die Höhe der Linie und die Methode, um die sichtbaren Linien zu erhalten, und speichern Sie die Auswahl getrennt von der Position.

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

Scrollen Sie zur Mitte und ändern Sie die Zusammensetzung des Modells.

[Referenz zum Beispiel](/de/components/virtual-rows/)

## Ergebnis prüfen

Überprüfen Sie das Zeileneinfügen / Entfernen in der Mitte, verschieben und bearbeiten Sie die sichtbare Zeichenfolge nach dem Scrollen.

## Was FFCrate unterstützt

Slint ModelTracker Punktereignisse und aufgeschobene Modelle werden manuell neu geschrieben.

[FFCrate-Dokumentation](/de/libraries/layout/) · [Primärquelle](https://docs.slint.dev/latest/docs/rust/slint/trait.Model)
