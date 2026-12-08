# Grid

Ordne Inhalte in einem Raster mit festen und proportionalen Spaltenbreiten an.

Plattformen - macOS, Windows und das Web.

[Storybook-Steuerungen](/playground/components/grid/) · [Eingebautes Beispiel](/playground/embed/components/grid/)

## JSX

```rust
use ffcrate::{Node, Track, component, hooks::Scope, view};

#[component]
fn example(_cx: &mut Scope<'_>, cells: Vec<Node>) -> Node {
    view! {
        <Grid columns={[Track::Pixels(112.0), Track::Fr(1.0)]} gap={10.0}>{cells}</Grid>
    }
}
```

## Beispiel

```rust
use ffcrate::{Node, Track, hooks::Scope, view};

fn grid(_cx: &mut Scope<'_>) -> Node {
    view! {
        <Grid columns={[Track::Pixels(112.0), Track::Fr(1.0)]} gap={10.0}>
            <Text text="Plan"/>
            <Text text="90 items"/>
            <Text text="Facts"/>
            <Text text="87 items"/>
        </Grid>
    }
}
```

## Methoden

- `columns` ( `Iterable<Track>` ) - Gibt die Größe und Anzahl der Spalten an.
- `Track::Pixels / Track::Fr` ( `f32` ) - Größe in logischen Pixeln oder Bruchteil der verbleibenden Breite.
- `gap` ( `f32` ) - Die Lücke zwischen Zellen und Zeilen.

### Fest- und Teilkolonnen

Stellen Sie die Festbreite unter der Zeilennummer aus und geben Sie den Rest zur Beschreibung. Die Tricks `Fr(1.0)` und `Fr(2.0)` teilen den Rest im Verhältnis von einem zu zwei.

### Höhen der Linie

Die Zellen füllen die Zellen in einer Reihe ab. Der natürliche Renderer verwendet die Höhe des höchsten Inhalts in der Zeile. Für Aufzeichnungen mit Sortierung und Titeln verwenden Sie Tabelle.

[Rust API](/api/rust/ffcrate/struct.Node.html#method.grid)
