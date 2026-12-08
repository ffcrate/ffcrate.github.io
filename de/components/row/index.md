# Row

Ordne Kinder nebeneinander an und richte sie auf der Querachse aus.

Plattformen - macOS, Windows und das Web.

[Storybook-Steuerungen](/playground/components/row/) · [Eingebautes Beispiel](/playground/embed/components/row/)

## JSX

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn example(_cx: &mut Scope<'_>, caption: &str) -> Node {
    view! {
        <Row class="items-center gap-2">
            <Text text="Parts"/>
            <Spacer class="flex-1" />
            <Text text={caption}/>
        </Row>
    }
}
```

## Beispiel

```rust
use ffcrate::{Align, ColorRole, Node, hooks::Scope, view};

fn row(_cx: &mut Scope<'_>) -> Node {
    view! {
        <Row align={Align::Center} gap={12.0}>
            <Text bold={true} text="Project Atlas"/>
            <Spacer flex={1.0}/>
            <Text color_role={ColorRole::Positive} text="in work"/>
        </Row>
    }
}
```

## Methoden

- `align` ( `Align` ) — Vertikale Ausrichtung innerhalb einer Zeile.
- `gap` ( `f32` ) — Intervall zwischen benachbarten Elementen.
- `child / children` ( `Node / collection Node` ) - Die Reihenfolge der Elemente entspricht der Reihenfolge der Addition.

### Horizontales Fluss

Stellen Sie die Zeichen, Namen und Knoten in eine Reihe. Verwenden Sie für Signaturen mit Ikonen `Align::Center` so dass die Elemente unterschiedlicher Höhe eine gemeinsame vertikale Mitte haben.

### Anpassung in Breite

Stellen Sie einen Signatur `flex(1.0).wrap(true)`, wenn es den Rest der Zeile umfasst und übertragen wird. Für mehrere Zeilen mit gemeinsamen Stühlen verwenden Sie Grid.

[Rust API](/api/rust/ffcrate/struct.Node.html#method.row)
