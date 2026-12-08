# Overlay-Ebenen

Verankere ein Popup oder einen Tooltip an einem Steuerelement, öffne einen modalen Dialog oder verschiebe eingebundene Inhalte in ein Portal.

Plattformen — macOS · Windows · Web.

Ein Popup wählt seine Position anhand von Anker und Fenstergrenzen. Im modalen Dialog bleibt der Tab-Fokus, beim Schließen kehrt er zurück.

Mit einer stabilen `GlobalId` kannst du eingebundene Inhalte im selben Fenster verschieben. `Scope::render_retained` verwendet den Unterbaum bei gleichen Eingaben weiter.

## Schnellstart

macOS oder Windows · aus der Wurzel des Reservators

```sh
cargo run --locked --offline -p ffcrate-gallery
```

Wählen Sie in Layers einen Schildschirm, klicken Sie auf den Move Editor und überprüfen Sie, ob der Text und die Abrechnung gespeichert sind.

## JSX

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

## Verwendung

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
        <Column gap={8.0} align={Align::Start}>
            <Button key={move_it} action={move_it} label="Inline / portal"/>
            <Portal id={GlobalId::new(16)} layer={layer}>
                <Input key={edit} action={edit} width={212.0} text={draft.get().as_str()}
                       placeholder="Write a note" background_role={ColorRole::Field}
                       border_role={ColorRole::Border} radius={6.0}/>
            </Portal>
        </Column>
    }
}
```

## Rust API

### Überlie

- [`Dialog`](/api/rust/ffcrate/struct.Dialog.html) Modal-Schicht mit begrenztem Fokus.
- [`Popup`](/api/rust/ffcrate/struct.Popup.html) - Ein Pop-up-Layer neben dem Anker.
- [`Popover`](/api/rust/ffcrate/struct.Popover.html) - Gebundenes Panel mit einem Header.
- [`Tooltip`](/api/rust/ffcrate/struct.Tooltip.html) - Ein Tipp beim Fokussieren oder Zeigen.

### Transfer und Platzierung

- [`Portal`](/api/rust/ffcrate/struct.Portal.html) Befestigen Sie den Knoten in einem Baum oder in einer separaten Schicht.
- [`GlobalId`](/api/rust/ffcrate/struct.GlobalId.html) Die Identität der Komponente zwischen den Eltern des gleichen Fensters.
- [`Placement`](/api/rust/ffcrate/enum.Placement.html) Bevorzugte Position des Panels relativ zum Anker.
- [`Scope::render_retained`](/api/rust/ffcrate/hooks/struct.Scope.html#method.render_retained) Behält die berechnete Ansicht an geeigneten Eingaben bei.

## Beschränkungen

- Ein GlobalId entspricht einem aktiven Exemplar im Fenster. Bei der Übertragung bewahren Sie den Knoten-Typ und die offensichtlichen Schlüssel.
