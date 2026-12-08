# Portal

Verschiebe eingebundenen Inhalt in eine Ebene desselben Fensters und behalte seinen Zustand mit einer stabilen GlobalId.

Plattformen - macOS, Windows und das Web.

[Storybook-Steuerungen](/playground/components/portal/) · [Eingebautes Beispiel](/playground/embed/components/portal/)

## JSX

```rust
use ffcrate::{GlobalId, Layer, Node, Placement, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>, anchor: u64, floating: bool, editor: Node) -> Node {
    let id = GlobalId::new(cx.action("editor"));
    let layer = floating.then(|| Layer::anchored(anchor, Placement::Below));
    view! { <Portal id={id} layer={layer}>{editor}</Portal> }
}
```

## Beispiel

```rust
use ffcrate::{Align, GlobalId, Layer, Node, Placement, component, hooks::Scope, view};

#[component]
fn portal(cx: &mut Scope<'_>) -> Node {
    let floating = use_state(|| false);
    let move_it = on_press(|e| floating.update(e, |value| !value));
    let layer = (*floating.get()).then(|| Layer::anchored(move_it, Placement::Below));
    view! {
        <Column align={Align::Center} gap={12.0}>
            <Button key={move_it} action={move_it} label="Moving the field"/>
            <Portal id={GlobalId::new(34)} layer={layer}>
                <Input key={33} width={205.0} placeholder="Blackness at transfer"/>
            </Portal>
        </Column>
    }
}
```

## Methoden

- `new` ( `(GlobalId, impl Into<Node>)` ) - Portable Subtree ID und Inhalte.
- `layer` ( `Layer` ) - Ausgabe in der vorbestimmten Positionsschicht.
- `Layer::anchored / Layer::centered` ( `(u64, Placement) / ()` ) - Positionierung relativ zum Anker oder zur Mitte des Fensters.

### Übermittlung des bestehenden Redaktors

Geben Sie einen Schwarzenlag ein, ziehen Sie ihn in eine Schicht und um. Bewahren Sie die gleiche `GlobalId` und die Schlüssel innerhalb des Unterwäsches. Welche Teile der Szene jetzt schafft Portal, kann sich ändern.

### Grenze der Identität

Eine `GlobalId` bezieht sich auf eine vergrößerte Unterwände im Fenster. Wählen Sie eine Ausgangsstelle für die Bildung. `Layer::anchored` verbindet den Ausgangsgehalt mit dem Kaker und `Layer::centered` legt ihn in der Mitte.

[Rust API](/api/rust/ffcrate/struct.Portal.html)
