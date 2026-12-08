# Winkelmaterial / CDK → FFCrate

Bibliothek · Teilabdeckung

25.053 GitHub · Material und CDK-Sterne bei 2026-12-04. [Indikatorquelle](https://github.com/angular/components)

## API-Zuordnung

| Im Originalentwurf | Im FFCrate |
| --- | --- |
| `MatFormField, MatSelect, MatTable` | `Field, Select, ffcrate-table` |
| `Overlay, FocusMonitor, MatDialog` | Popup/Popover, Dialog- und Fokusteams |

## Funktion portieren

Formularfelder, Overlay/Portal, Menü, Registerkarte und virtuelles Scrollen neu zuordnen. Für CDK-Tabelle und DragDrop: ffcrate-table und ffcrate-dnd markieren Sie Token und Dichte in der Theme-Ebene.

### Formularfeld, Auswahl und Tabelle

Beschriftung, Hinweis, Filter und Auswahl verschieben. Für eine Tabelle das Spaltenmodell und die Typen separat festlegen.

`select.rs`

```rust
use ffcrate::{ActionKind, Node, Select, SelectOption, SelectState, hooks::Scope, view};

fn select(cx: &mut Scope<'_>) -> Node {
    let key = cx.action("lines");
    let options = [
        SelectOption::new(1, "Design"),
        SelectOption::new(2, "Research"),
        SelectOption::new(3, "Writing"),
    ];
    let picker = Select::new(key, cx.action("choose"), "Category", &options).searchable(true);
    // The picker routes every event kind to the same action ID.
    for kind in [
        ActionKind::Press,
        ActionKind::Change,
        ActionKind::ItemPress,
        ActionKind::Key,
    ] {
        cx.on("choose", kind, |e| {
            let mut state = SelectState::load(e.model, e.action.window, key);
            if picker.update(&mut state, e.action, e.commands) {
                state.store(e.model, e.action.window, key);
            }
        });
    }
    let state = SelectState::load(cx.model(), cx.window(), key);
    view! { <Select control={picker} state={&state}/> }
}
```

**Änderungen überprüfen**

Wählen Sie die Option von der Tastatur aus und überprüfen Sie die Fehlerbeschreibung.

[Referenz zum Beispiel](/de/components/select/)

### CDK Overlay, a11y und focus

Ersetzen Sie den Portal-Outlet durch eine Schichtgrenze und einen Fokus, koordinieren Sie Flucht, Hintergrund und kehren Sie zum Trigger zurück.

`dialog.rs`

```rust
use ffcrate::{GlobalId, Node, component, hooks::Scope, view};

#[component]
fn dialog(cx: &mut Scope<'_>) -> Node {
    let open = use_state(|| false);
    let show = on_press(|e| open.set(e, true));
    let close = on_press(|e| open.set(e, false));
    let layer = (*open.get()).then(|| {
        view! {
            <Dialog id={GlobalId::new(30)} title="Check the report?" on_dismiss={close}>
                <Button key={close} action={close} label="Done"/>
            </Dialog>
        }
    });
    view! {
        <View class="items-center">
            <Button key={show} action={show} label="Check the report" />
            {layer}
        </View>
    }
}
```

**Änderungen überprüfen**

Schauen Sie sich den Tab, Escape und zwei verschachtelte Schichten an.

[Referenz zum Beispiel](/de/components/dialog/)

## Ergebnis prüfen

Überprüfen Sie Fokus und Flucht in Overlay, Beschriftung / Fehlerbänder, Drag & Drop-Validierung, wenn gespeichert.

## Was FFCrate unterstützt

CDK hat kopflose Primitive mit ihren eigenen Besonderheiten, und jede komplexe Kombination ist eine separate Geschichte.

[FFCrate-Dokumentation](/de/libraries/layers/) · [Primärquelle](https://material.angular.dev/)
