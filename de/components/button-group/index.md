# ButtonGroup

Verbinde benachbarte Schaltflächen optisch und behalte ihre eigenen Aktionen bei.

Plattformen - macOS, Windows und das Web.

[Storybook-Steuerungen](/playground/components/button-group/) · [Eingebautes Beispiel](/playground/embed/components/button-group/)

## JSX

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn example(_cx: &mut Scope<'_>, previous: u64, next: u64) -> Node {
    view! {
        <ButtonGroup>
            <Button key={previous} action={previous} label="Back to"/>
            <Button key={next} action={next} label="Next."/>
        </ButtonGroup>
    }
}
```

## Beispiel

```rust
use ffcrate::{Align, BuiltinIcon, Node, component, hooks::Scope, view};

#[component]
fn button_group(cx: &mut Scope<'_>) -> Node {
    let count = use_state(|| 2_i32);
    let down = on_press(|e| count.update(e, |n| (n - 1).max(0)));
    let up = on_press(|e| count.update(e, |n| n.saturating_add(1)));
    view! {
        <Column align={Align::Center} gap={9.0}>
            <ButtonGroup>
                <Button key={down} action={down} label="Decrease" icon={BuiltinIcon::Minus}/>
                <Button key={up} action={up} label="Increase" icon={BuiltinIcon::Plus}/>
            </ButtonGroup>
            <Text text={format!("Instances: {}", count.get())}/>
        </Column>
    }
}
```

## Methoden

- `new` ( `Iterable<Button>` ) - Tasten in visueller Gruppenreihenfolge.
- `Button::selected` ( `bool` ) - Markiert die aktive Schaltfläche, wenn die Gruppe den Modus steuert.

### Verwandte Aktionen

Die Gruppe legt die Knoten in eine Reihe mit minimaler Schall und rechten Winkel. Es ist geeignet, zwischen den Aufzeichnungen oder gemeinsam aufgelegenen Tools zu wechseln.

### Schlüssel und Aktionen

Stellen Sie für jeden Button einen einzigartigen Schlüssel und eine eigene Aktions-ID fest. Speichern Sie den Status der Auswahl im Modell und übertragen Sie `selected` einen bestimmten Button. Verwenden Sie RadioGroup für die gegenseitige Auswahl mit der allgemeinen Tastaturnavigation.

[Rust API](/api/rust/ffcrate/struct.ButtonGroup.html)
