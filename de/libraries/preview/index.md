# Gerätevorschau

Prüfe Layout, Eingabe und Safe Areas in der Browser-Vorschau mit Profilen für macOS, Windows, iOS und Android.

Plattformen – Web · Profile von macOS, Windows, iOS und Android .

Die Wasm-Vorschau führt die Szene aus und zeichnet sie auf Canvas. Das Profil liefert Viewport und Safe-Area-Ränder.

Probiere Schaltflächen, Scrollen, Texteingabe und Gesten im Browser aus. Prüfe Systemdienste und natives Rendering auf dem Zielgerät.

## Schnellstart

Rust wasm32-unknown-unknown · aus der Wurzeln der Rezeptor

```sh
./scripts/build-docs.sh
```

Öffnen Sie /preview/ auf dem Dokumentationsserver. Wählen Sie die Bühne, das Profil und die Orientierung aus. Die Bühne wird nach dem ausgewählten Gerät neu berechnet.

## JSX

```rust
use ffcrate::{Node, component, hooks::Scope, view};
use ffcrate_preview::{Device, Orientation};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let landscape = use_state(|| false);
    let rotate = on_press(|e| landscape.update(e, |value| !value));
    let orientation = if *landscape.get() {
        Orientation::Landscape
    } else {
        Orientation::Portrait
    };
    let viewport = Device::Ios.viewport(orientation);
    let work = viewport.content();
    let size = format!("iOS: {} × {} px", viewport.size.width, viewport.size.height);
    let area = format!("Content area: {} × {} px", work.width, work.height);

    view! {
        <Column gap={8.0}>
            <Text text={size} bold={true}/>
            <Text text={area}/>
            <Button key={rotate} action={rotate} label="Change orientation"/>
        </Column>
    }
}
```

## Verwendung

```rust
use ffcrate::{Node, component, hooks::Scope, view};
use ffcrate_preview::{Device, Orientation};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let landscape = use_state(|| false);
    let rotate = on_press(|e| landscape.update(e, |value| !value));
    let orientation = if *landscape.get() {
        Orientation::Landscape
    } else {
        Orientation::Portrait
    };
    let viewport = Device::Ios.viewport(orientation);
    let work = viewport.content();
    let size = format!("iOS: {} × {} px", viewport.size.width, viewport.size.height);
    let area = format!("Content area: {} × {} px", work.width, work.height);

    view! { <Button key={rotate} action={rotate} label={area}/> }
}
```

## Rust API

### Profil

- [`Device`](/api/rust/ffcrate_preview/enum.Device.html) Plattformprofile und Canvas Free Area.
- [`Orientation`](/api/rust/ffcrate_preview/enum.Orientation.html) - Porträt und Landschaft Platzierung.
- [`Viewport::content`](/api/rust/ffcrate_preview/struct.Viewport.html#method.content) Berechnet den Arbeitsbereich unter Berücksichtigung des sicheren Bereichs.

### Gastgeber und Veranstaltungen

- [`Preview::paint`](/api/rust/ffcrate_preview/struct.Preview.html#method.paint) Zeichnung und Anwendung von Effekten nach der Installation.
- [`Preview::dispatch`](/api/rust/ffcrate_preview/struct.Preview.html#method.dispatch) Übertragung von Benutzer- und Plattformereignissen.
- [`Preview::configure`](/api/rust/ffcrate_preview/struct.Preview.html#method.configure) Aktualisieren Sie das Profil, das Thema und die Bewegungseinstellungen.

## Beschränkungen

- Canvas Zeichnen Sie ein Baum FFCrate in der Geometrie des ausgewählten Profils. Systemdialogen, das Verhalten der Hardware-Sensoren und die Genauigkeit der Systemschrift werden in der Zielvorgabe überprüft.
