# GLib / GObject → FFCrate

Bibliothek · Benötigt einen Adapter

1.778 GitHub · GLib Spiegelsterne bei 2026-12-04. [Indikatorquelle](https://github.com/GNOME/glib)

## API-Zuordnung

| Im Originalentwurf | Im FFCrate |
| --- | --- |
| `GObject properties, signal, notify` | Typisiertes Bild und StoreSignal |
| `MainContext, idle_add, GTask` | Team und Worklet |

## Funktion portieren

Übertragen Sie Ihre Signal-, MainContext- und GSource-Timer in den Lebenszyklus des Besitzers. Schnappschuss Ihres Vermögens. Beschreiben Sie Eigentumsströme und trennen Sie Signale mit FFI.

### Eigenschaften, Notifizierung und Modell

Separate GObject-Daten vom GLib-Besitz. Native Adapter überträgt das Bild, wenn Sie benachrichtigen möchten, bereinigt die Verbindung.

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

Überprüfen Sie das anfängliche Lesen und Entfernen des Zuhörers.

[Referenz zum Beispiel](/de/libraries/hooks/#api)

### Grundlegende Zyklus- und Hintergrundaufgaben

Speichern Sie den GLib-Zyklus auf den alten Host, wenn er noch die Oberfläche bedient. Übertragen Sie umfangreiche Aufgaben mit einer widerrufenen ID.

`worklets.rs`

```rust
use ffcrate::{ActionKind, Node, component, hooks::Scope, view};

// Register the worker implementation under this ID in the host.
const PROGRAM: u64 = 39_202;

#[component]
fn calculate(cx: &mut Scope<'_>) -> Node {
    let status = use_state(|| "Idle".to_owned());
    let worker = use_worklet(PROGRAM);
    let run = on_press(|event| {
        status.set(event, "Running".to_owned());
        worker.spawn(event);
        worker.run(event, "48");
    });
    let cancel = on_press(|event| worker.cancel(event));
    cx.on_worklet(&worker, |event| match event.action.kind {
        ActionKind::WorkletProgress
        | ActionKind::WorkletSucceeded
        | ActionKind::WorkletFailed => status.set(event, event.action.value.clone()),
        ActionKind::WorkletCancelled => status.set(event, "Cancelled".to_owned()),
        _ => {}
    });
    view! {
        <View class="gap-2">
            <Text text={status.get()} />
            <Row class="gap-2">
                <Button action={run} label="Calculate" />
                <Button action={cancel} label="Cancel" />
            </Row>
        </View>
    }
}
```

**Änderungen überprüfen**

Füllen Sie das Fenster während der Aufgabe aus und überprüfen Sie die Bereinigung.

[Referenz zum Beispiel](/de/libraries/hooks/#api)

## Ergebnis prüfen

Überprüfen Sie nach GTask-Stornierung, Timer-Löschung und keinem Anruf nach dem Herunterfahren.

## Was FFCrate unterstützt

Der Haupt-GLib-Zyklus verbleibt im GTK-Host. FFCrate setzt auf eigene OS-Zyklen.

[FFCrate-Dokumentation](/de/libraries/worklets/) · [Primärquelle](https://docs.gtk.org/glib/)
