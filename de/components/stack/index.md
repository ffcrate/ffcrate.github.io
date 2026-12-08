# Stack

Lege Kinder übereinander, etwa einen Text auf ein Bild.

Plattformen - macOS, Windows und das Web.

[Storybook-Steuerungen](/playground/components/stack/) · [Eingebautes Beispiel](/playground/embed/components/stack/)

## JSX

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn example(_cx: &mut Scope<'_>, artwork: Node, label: Node) -> Node {
    view! {
        <Stack height={168.0}>
            {artwork}
            {label}
        </Stack>
    }
}
```

## Beispiel

```rust
use ffcrate::{Align, ColorRole, ImageFit, Node, hooks::Scope, view};

fn stack(_cx: &mut Scope<'_>) -> Node {
    view! {
        <Stack height={140.0}>
            <Image src="/assets/preview/press.png" fit={ImageFit::Cover}/>
            <Column padding={12.0} align={Align::Start}>
                <Text text="Project Atlas" padding={8.0} radius={8.0} background_role={ColorRole::Surface}/>
            </Column>
        </Stack>
    }
}
```

## Methoden

- `child / children` ( `Node / collection Node` ) - Fügt Schichten von unten nach oben hinzu.
- `width / height` ( `f32` ) - Verfügbarer Overlay-Bereich in logischen Pixeln.

### Ordnung der Zeichnung

Stellen Sie das Bild zum ersten und das Informations-Panel mit dem zweiten Zoll. Der spätere Knochen wird über dem frühen gezeichnet.

### Lokale Steuer

Größe Stack kann über `width` und `height` angegeben werden. Für die Schicht, die an der Button über der gesamten Szene festgelegt werden muss, verwenden Sie Popup.

[Rust API](/api/rust/ffcrate/struct.Node.html#method.stack)
