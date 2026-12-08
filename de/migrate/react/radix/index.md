# Radix Primitiven → FFCrate

Bibliothek · Teilabdeckung

19.779 GitHub Sterne bei 2026-12-04. [Indikatorquelle](https://github.com/radix-ui/primitives)

## API-Zuordnung

| Im Originalentwurf | Im FFCrate |
| --- | --- |
| `open/onOpenChange, Portal, asChild` | `Dialog/Popover, Layer, GlobalId` |
| `FocusScope, onEscapeKeyDown, onPointerDownOutside` | Fokusbefehle, Layerregeln |

## Funktion portieren

Übertragen Sie verwaltetes Öffnen, Auslöser und Container auf Dialog / Popover / Tooltip und Layer / Portal. Kartenfokus, Verschachtelung und Schließen außerhalb des Bereichs.

### Kontrollierte Öffnung und Portal

Lassen Sie den Öffnungszustand dem Elternteil gehören, ersetzen Sie den asChild-Anhang durch einen eindeutigen Trigger und eine Portal-ID.

`layers.rs`

```rust
use ffcrate::{ActionKind, Align, ColorRole, GlobalId, Layer, Node, Placement, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let draft = use_state(String::new);
    let floating = use_state(|| false);
    let move_it = on_press(|e| floating.update(e, |value| !value));
    let edit = on(ActionKind::Change, |e| {
        draft.set(e, e.action.value.clone())
    });
    let layer = (*floating.get()).then(|| Layer::anchored(move_it, Placement::Below));

    view! {
        <Column gap={9.0} align={Align::Start}>
            <Button key={move_it} action={move_it} label="Move draft"/>
            <Portal id={GlobalId::new(16)} layer={layer}>
                <Input key={edit} action={edit} width={212.0} text={draft.get().as_str()}
                       placeholder="Write a note" background_role={ColorRole::Field}
                       border_role={ColorRole::Border} radius={6.0}/>
            </Portal>
        </Column>
    }
}
```

**Änderungen überprüfen**

Übertragen Sie den Editor zum Portal und zurück, wobei der Wert gespeichert wird.

[Referenz zum Beispiel](/de/libraries/layers/)

### Keyboard, FocusScope und DismissableLayer

Notieren Sie sich die Reihenfolge des Fokus, die Hintergrundblockierung und die Schließregeln mit einem Klick von außen für jede Ebene.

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

Überprüfen Sie Escape, Tab, Touch und kehren Sie zum ursprünglichen Trigger zurück.

[Referenz zum Beispiel](/de/components/dialog/)

## Ergebnis prüfen

Überprüfen Sie Escape, Focus Return, überlappende Schichten, berühren und übertragen Sie eine GlobalId in Portal.

## Was FFCrate unterstützt

Die Muster der FFCrate-Komponenten sind unterschiedlich. AsChild DOM-Attribute und Radix CSS-Selektoren müssen ersetzt werden.

[FFCrate-Dokumentation](/de/libraries/layers/) · [Primärquelle](https://www.radix-ui.com/primitives/docs/overview/introduction)
