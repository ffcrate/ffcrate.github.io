# FFCrate-Kern

Baue eine Szene aus ihrem Zustand, verarbeite Aktionen und rendere den Baum auf einer nativen Canvas oder im Browser-DOM.

Plattformen — macOS · Windows · Web.

`Scene::view` baut den Knotenbaum aus dem Modell. Der Host leitet Eingaben an `Scene::update` weiter, führt Fensterbefehle aus und rendert den nächsten Baum.

Halte Knotenschlüssel stabil, um Fokus, Scrollposition und Editorzustand zu erhalten. Der Kern unterstützt `no_std` mit `alloc`. Ein Embedded-Board braucht einen Host für Eingabe und Zeichnen.

## Schnellstart

macOS oder Windows · aus der Wurzel des Reservators

```sh
cargo run --locked --offline -p ffcrate --example counter
```

In dem geöffneten Fenster klicken Sie auf Increment. Die Bedeutung ändert sich in der Szene und der Host zeigt ein neues Baum an.

## JSX

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let advance = on_press(|event| {
        let count = event.model.number("count").saturating_add(1);
        event.model.set("count", count.to_string());
    });
    let count = cx.model().number("count");

    view! {
        <Column gap={12.0}>
            <Text font_size={20.0} bold={true} text={format!("Completed tasks: {count}")}/>
            <Button key={advance} action={advance} label="Complete task"/>
        </Column>
    }
}
```

## Verwendung

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let advance = on_press(|event| {
        let count = event.model.number("count").saturating_add(1);
        event.model.set("count", count.to_string());
    });
    let count = cx.model().number("count");

    view! { <Button key={advance} action={advance} label={format!("Add item · {count}")}/> }
}
```

## Rust API

### Szene und Zustand

- [`Scene`](/api/rust/ffcrate/trait.Scene.html) Erstellt einen Baum, wendet Aktionen an und empfängt Lebenszyklusereignisse.
- [`Model`](/api/rust/ffcrate/struct.Model.html) Speichert die Werte und den Zustand der zusammengebauten Komponenten.
- [`View`](/api/rust/ffcrate/struct.View.html) Bestimmt das Fenster und die Route, für die der Baum gebaut ist.
- [`Action`](/api/rust/ffcrate/struct.Action.html) Liefert Ereignistyp, Zielschlüssel, Wert und Koordinaten.

### Nüsse und Negation

- [`Node`](/api/rust/ffcrate/struct.Node.html) Ein Knoten von Text, Container oder interaktives Element.
- [`Ui`](/api/rust/ffcrate/struct.Ui.html) misst Holz, verarbeitet Input und zieht durch Canvas.
- [`Canvas`](/api/rust/ffcrate/trait.Canvas.html) Ein Zeichnungsvertrag, den der Host umsetzt.

## Beschränkungen

- Wählen Sie bei Ihren Schlüssen einzigartige Werte im Fenster aus. Der Schlüssel und die Aktionsidentifikator haben verschiedene Ziele.
