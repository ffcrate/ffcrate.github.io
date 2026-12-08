# Tooltip

Zeige einen kurzen Hinweis bei Hover oder Tastaturfokus.

Plattformen - macOS, Windows und das Web.

[Storybook-Steuerungen](/playground/components/tooltip/) · [Eingebautes Beispiel](/playground/embed/components/tooltip/)

## JSX

```rust
use ffcrate::{GlobalId, Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>, anchor: u64) -> Node {
    let id = GlobalId::new(cx.action("tooltip"));
    view! { <Tooltip id={id} anchor={anchor} text="Production in sheets"/> }
}
```

## Beispiel

```rust
use ffcrate::{Align, GlobalId, Node, hooks::Scope, view};

fn tooltip(_cx: &mut Scope<'_>) -> Node {
    view! {
        <Column align={Align::Center}>
            <Button key={31} action={0} label="DT"/>
            <Tooltip id={GlobalId::new(32)} anchor={31} text="Time spent on this task"/>
        </Column>
    }
}
```

## Methoden

- `new` ( `(GlobalId, u64, impl Into<String>)` ) - Tipp-ID, Ankerschlüssel und Text.
- `Node::key` ( `u64` ) - Ein stabiler, expliziter Schlüssel wird an den Anker übertragen.

### Ein kurzer zusätzlicher Hinweis

Schließen Sie Tooltip an den Button-Schlüssel, um die Aktion oder die Messungseinheit zu erklären. Die Anweisungen, die Sie benötigen, um das Formular zu füllen, werden in der sichtbaren `Field::help` eingestellt.

### Möglichkeiten zu öffnen

Zeigen Sie den Indikator an oder übersetzen Sie den Fokus mit der Tastatur. Für interaktive Inhalte mit Knoten und Links verwenden Sie Popover.

[Rust API](/api/rust/ffcrate/struct.Tooltip.html)
