# Column

Ordne Kinder untereinander an und setze einen gemeinsamen Abstand.

Plattformen - macOS, Windows und das Web.

[Storybook-Steuerungen](/playground/components/column/) · [Eingebautes Beispiel](/playground/embed/components/column/)

## JSX

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn example(_cx: &mut Scope<'_>) -> Node {
    view! {
        <View class="gap-2">
            <Text class="font-bold" text="Project" />
            <Text text="Printing site"/>
        </View>
    }
}
```

## Beispiel

```rust
use ffcrate::{Align, ColorRole, Node, hooks::Scope, view};

fn column(_cx: &mut Scope<'_>) -> Node {
    view! {
        <Column align={Align::Center} gap={8.0}>
            <Text bold={true} text="Project Atlas"/>
            <Text text="Design review"/>
            <Text color_role={ColorRole::Positive} text="Report is ready"/>
        </Column>
    }
}
```

## Methoden

- `gap` ( `f32` ) - Abstand zwischen Tochterknoten in logischen Pixeln.
- `align` ( `Align` ) - Querausrichtung von Tochterknoten.
- `flex` ( `f32` ) - Der Anteil des freien Speicherplatzes, den ein Knoten im Elternstrom erhält.

### Vertikalstrom

Sammeln Sie den Unterschrift, das Eingabe- und die Einladungfeld in einen Block. `gap` stellt einen Abstand zwischen den Nachbarn fest und `padding` hinterlässt die Felder an den Rand der gesamten Kolonne.

### Verteilung der Plätze

Weisen Sie dem scrollbaren Teil der Spalte `flex(1.0)` zu, damit er den Platz zwischen Kopf- und Fußbereich ausfüllt. In Spalten legt `Align` die horizontale Ausrichtung fest.

[Rust API](/api/rust/ffcrate/struct.Node.html#method.column)
