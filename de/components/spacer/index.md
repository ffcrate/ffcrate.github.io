# Spacer

Reserviere einen festen Abstand oder fülle den freien Platz.

Plattformen - macOS, Windows und das Web.

[Storybook-Steuerungen](/playground/components/spacer/) · [Eingebautes Beispiel](/playground/embed/components/spacer/)

## JSX

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn example(_cx: &mut Scope<'_>) -> Node {
    view! {
        <Row>
            <Text text="Project ID"/>
            <Spacer flex={1.0}/>
            <Text text="42"/>
        </Row>
    }
}
```

## Beispiel

```rust
use ffcrate::{Align, ColorRole, Node, hooks::Scope, view};

fn spacer(_cx: &mut Scope<'_>) -> Node {
    view! {
        <Row align={Align::Center}>
            <Text text="Report"/>
            <Spacer flex={1.0}/>
            <Text text="PDF" padding={7.0} background_role={ColorRole::Control}/>
        </Row>
    }
}
```

## Methoden

- `width / height` ( `f32` ) - Die Größe des festen Intervalls.
- `flex` ( `f32` ) - Anteil des freien Raums entlang der Elternachse.

### Festlegung Ort

Verwenden Sie `width(20.0)` zwischen zwei Elementen in Row oder `height(12.0)` in Column. Für einheitliche Abstände in der gesamten Gruppe verwenden Sie `gap`.

### Flexible Stelle

Ein `flex(1.0)` zwischen dem Titel und dem Button zieht den Button nach der Randseite. Zwei flexible Intervalls mit gleichem Koeffizient zentrieren die Inhalte miteinander.

[Rust API](/api/rust/ffcrate/struct.Node.html#method.spacer)
