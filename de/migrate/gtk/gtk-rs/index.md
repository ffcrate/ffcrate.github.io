# gtk-rs → FFCrate

Bibliothek · Benötigt einen Adapter

2.360 GitHub-Sterne bei 2026-12-04. [Indikatorquelle](https://github.com/gtk-rs/gtk4-rs)

## API-Zuordnung

| Im Originalentwurf | Im FFCrate |
| --- | --- |
| `gtk4::Widget, gio::ListModel, composite template` | Node, View und Stage |
| `glib::clone!, connect_*, MainContext` | use_effect, StoreSignal und Host |

## Funktion portieren

Speichern Sie das Rust-Datenmodell und heben Sie die GTK-Bindung hervor. Übertragen Sie einen Bildschirm mit Layout, Gesten und Abonnements in Szene und übertragen Sie die GTK-Systemaktionen über die Schnittstelle.

### Objekte GTK und Rust -views

Der Kern der Domäne kann in Rust wiederverwendet werden. Separate gtk4-Objekte von Rust-Strukturen und erstellen Sie eine neue Benutzeroberfläche aus Daten.

`composition.rs`

```rust
use ffcrate::{Node, view};

fn order_row(title: &str, urgent: bool) -> Node {
    view! {
        <Row class="items-center gap-2">
            <Text text={title}/>
            {if urgent { <Text text="Urgent"/> }}
        </Row>
    }
}
```

**Änderungen überprüfen**

Ein einzelnes Gerät gibt die gleichen Tasten und Zeilentext.

### Rc, glib::clone und Abonnements

Verwenden Sie Snapshot und das Signal am Rand des Rust-Hosts, entfernen Sie die Verbindung, wenn Sie geschlossen sind.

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

Ändern Sie das Originalmodell nach dem Schließen und prüfen Sie auf keinen Anruf.

[Referenz zum Beispiel](/de/libraries/hooks/#api)

## Ergebnis prüfen

Überprüfen Sie die Fokusreihenfolge, Drag and Drop, schließen Sie den Dialog und aktualisieren Sie die Daten nach der Rückkehr.

## Was FFCrate unterstützt

Für natives Linux verwenden Sie einen vorhandenen Pilot-Host.Der Browser und die unterstützten nativen Hosts können aus einer gemeinsamen Szene zusammengesetzt werden.

[FFCrate-Dokumentation](/de/libraries/core/) · [Primärquelle](https://gtk-rs.org/gtk4-rs/stable/latest/docs/gtk4/)
