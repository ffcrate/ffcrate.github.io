# Slot

Tausche den aktiven Kindbildschirm aus, während das umgebende Layout und seine Hooks eingebunden bleiben.

Plattformen - macOS, Windows und das Web.

[Storybook-Steuerungen](/playground/components/slot/) · [Eingebautes Beispiel](/playground/embed/components/slot/)

## JSX

```rust
use ffcrate::{GlobalId, Node, View, component, hooks::Scope, routing::Slot, view};

#[component]
fn example(cx: &mut Scope<'_>, route: &View, page: Node) -> Node {
    let id = GlobalId::new(cx.action("outlet"));
    Slot::new(id).render(cx.model(), route, (), page, |_, outlet| {
        view! { <Column gap={12.0}>
            <Text text="Accountability" bold={true}/>
            {outlet}
        </Column> }
    })
}
```

## Beispiel

```rust
use ffcrate::{GlobalId, Node, View, component, hooks::Scope, routing::Slot, view};

#[component]
fn route_slot(cx: &mut Scope<'_>) -> Node {
    let details = use_state(|| false);
    let switch = on_press(|e| details.update(e, |value| !value));
    let route = if *details.get() {
        "/details/"
    } else {
        "/overview/"
    };
    let view = View {
        window: cx.window(),
        route: route.into(),
    };
    let title = if *details.get() {
        "Project Atlas details"
    } else {
        "Project overview"
    };
    let page = view! { <Text text={title} bold/> };
    let shell_title = knob(cx, "slot", "label");
    let shell = Slot::new(GlobalId::new(45)).render(cx.model(), &view, (), page, |_, outlet| {
        view! {
            <Column gap={10.0}>
                <Text text={shell_title} bold/>
                <Input key={46} placeholder="Enter the note in the common panel."/>
                {outlet}
            </Column>
        }
    });
    view! {
        <Column gap={10.0}>
            {shell}
            <Button key={switch} action={switch} label="Change the screen"/>
        </Column>
    }
}
```

## Methoden

- `Slot::new` ( `GlobalId` ) - Stabile Common Shell ID im Fenster.
- `render` ( `model, view, inputs, page, layout` ) - Legen Sie die Seite im allgemeinen Layout-Container fest.
- `dispatch` ( `model, action, commands, layout` ) - Überträgt Aktionen an den Shell-Hook-Bereich.

### Gesamtverpackung

Platzieren Sie Kopfbereich, Menü oder Editor neben `outlet`. Übergeben Sie bei einem Routenwechsel die neue Seite. Für dasselbe Layout behalten Sie `GlobalId` bei.

### Grenze der Aktualisierung

FFCrate neu benutzt die gebaute Decke, bis ihre Eingänge und die Werte des gelesenen Modells vereinbar sind. Wenn das aktive Menüpunkt den Aussehen der Decke beeinflusst, übertragen Sie es in `inputs`. Im Beispiel geben Sie eine Kennzeichnung ein und ändern Sie den Bildschirm.

### Datei Navigation

Exportieren Sie die Funktion `layout` von `_layout.rs` und legen Sie die übertragene Slot in das Holz. `Match::render_layouts` legt Abschnitte in die Kataloge ein. In der Geschichte der Datei-Layouts speichert die Schaltfläche Summary und Details einen Schaltflächen, einen Rechner und eine Schaltfläche beider Zeitschriften.

[Rust API](/api/rust/ffcrate/routing/struct.Slot.html)
