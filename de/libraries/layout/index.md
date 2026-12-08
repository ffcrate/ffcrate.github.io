# Layout und Listen

Ordne Kinder mit Flex oder Grid an. Verwende für lange Listen Scrollbereiche und virtualisierte Zeilen.

Plattformen — macOS · Windows · Web.

Setze Richtung, Abstand und Ausrichtung an `View`. Nutze feste oder proportionale Tracks für Raster und einen Stack zum Überlagern von Kindern.

`FlashList` und `VirtualRows` binden einen Bereich um den Viewport ein. Gib dem Scrollcontainer einen stabilen Schlüssel und jeder Zeile die ID ihres Datensatzes.

## Schnellstart

macOS oder Windows · aus der Wurzel des Reservators

```sh
cargo run --locked --offline -p ffcrate-gallery
```

Öffnen Sie Layout und vergleichen Sie die festen und flexiblen Spuren. In den Listen gibt es Schwingung und Virtualisierung.

## JSX

```rust
use ffcrate::{ColorRole, Node, Track, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let wide = use_state(|| true);
    let toggle = on_press(|e| wide.update(e, |value| !value));
    let columns = if *wide.get() {
        vec![Track::Pixels(108.0), Track::Fr(1.0)]
    } else {
        vec![Track::Fr(1.0)]
    };

    view! {
        <Column gap={12.0}>
            <Grid columns={columns} gap={8.0}>

                <Text text="Project Atlas" padding={9.0} radius={6.0} background_role={ColorRole::Control}/>
                <Text text="Design" padding={9.0} radius={6.0} background_role={ColorRole::Control}/>
                <Text text="Project Nova" padding={9.0} radius={6.0} background_role={ColorRole::Control}/>
                <Text text="Research" padding={9.0} radius={6.0} background_role={ColorRole::Control}/>
            </Grid>
            <Button key={toggle} action={toggle} label="Change column count"/>
        </Column>
    }
}
```

## Verwendung

```rust
use ffcrate::{ColorRole, Node, Track, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let wide = use_state(|| true);
    let toggle = on_press(|e| wide.update(e, |value| !value));
    let columns = if *wide.get() {
        vec![Track::Pixels(108.0), Track::Fr(1.0)]
    } else {
        vec![Track::Fr(1.0)]
    };

    view! {
        <Column gap={8.0}>
            <Grid columns={columns} gap={6.0}>
                <Text text="Plan" padding={9.0} radius={6.0} background_role={ColorRole::Control}/>
                <Text text="1,200 items" padding={9.0} radius={6.0} background_role={ColorRole::Control}/>
            </Grid>
            <Button key={toggle} action={toggle} label="Rebuild grid"/>
        </Column>
    }
}
```

## Rust API

### Container

- [`Node::row`](/api/rust/ffcrate/struct.Node.html#method.row) - Erfasst Tochterknoten horizontal.
- [`Node::column`](/api/rust/ffcrate/struct.Node.html#method.column) - Befindet Tochterknoten vertikal.
- [`Node::grid`](/api/rust/ffcrate/struct.Node.html#method.grid) Erstellt ein Raster mit festen und gemeinsamen Spuren.
- [`Node::stack`](/api/rust/ffcrate/struct.Node.html#method.stack) - Setzen Sie die Child-Elemente in der Reihenfolge.

### Schnitt und Liste

- [`Node::scroll_view`](/api/rust/ffcrate/struct.Node.html#method.scroll_view) Scrollen Sie den Tochterbaum in einem begrenzten Bereich.
- [`Node::flash_list`](/api/rust/ffcrate/struct.Node.html#method.flash_list) virtualisiert FlashItem-Strings.
- [`Node::virtual_rows`](/api/rust/ffcrate/struct.Node.html#method.virtual_rows) Virtualisiert seine eigenen Knoten mit einer gegebenen Zeichenfolgenhöhe.
- [`StickySidebar`](/api/rust/ffcrate/struct.StickySidebar.html) Haltet ein langes Panel im sichtbaren Teil seines Containers.

### Typen

- [`Track`](/api/rust/ffcrate/enum.Track.html) Gibt die Spur in logischen Pixeln oder Bruchteilen des freien Speicherplatzes an.
- [`Align`](/api/rust/ffcrate/enum.Align.html) - Wählt die Querachsenausrichtung.
- [`FlashItem`](/api/rust/ffcrate/struct.FlashItem.html) Speichert die ID, den Text und die zusätzliche Signatur der Zeile.

## Beschränkungen

- Geben Sie den Schlüssel an den drehenden Knoten und begrenzen Sie seine Höhe. Für Ihre eigenen virtuellen Zeilen sollte die gewählte Höhe mit ihrer Komplexität übereinstimmen.
