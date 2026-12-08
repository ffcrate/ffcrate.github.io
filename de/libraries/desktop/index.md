# Desktop-Host

Öffne native Fenster mit eigener Titelleiste und biete Steuerelemente in der Menüleiste oder im Infobereich an.

Plattformen — macOS · Windows .

AppKit- und Win32-Hosts öffnen mehrere Fenster, wählen Dateien in Systemdialogen, greifen auf die Zwischenablage zu und registrieren eigene Schriften.

`MenuBarExtra` öffnet ein FFCrate-Panel aus der Menüleiste oder dem Infobereich. Ein `Worker` kann weiterlaufen, wenn alle Fenster geschlossen sind.

## Schnellstart

macOS oder Windows · aus der Wurzel des Reservators

```sh
cargo run --locked --offline -p ffcrate-gallery
```

Öffnen Sie im Desktop das zweite Fenster, überprüfen Sie das Kontextmenü und den Vollbildmodus.

## JSX

```rust
use ffcrate::{GlobalId, Node, WindowSpec, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let presented = use_state(|| false);
    let toggle = on_press(|e| presented.update(e, |value| !value));
    let spec = WindowSpec::new("Project inspector", "inspector", 520, 370).custom_chrome(true);

    let window = if *presented.get() {
        view! {
            <Dialog id={GlobalId::new(36)} title={spec.title} on_dismiss={toggle}>
                <Text text={format!("{} × {} · /{}", spec.width, spec.height, spec.route)}/>
            </Dialog>
        }
    } else {
        view! { <Spacer/> }
    };
    view! {
        <Column gap={9.0}>
            <Text text="Secondary window route: inspector" wrap={true}/>
            <Button key={toggle} action={toggle} label="Show window"/>
            {window}
        </Column>
    }
}
```

## Verwendung

```rust
use ffcrate::{ColorRole, GlobalId, Node, WindowSpec, component, hooks::Scope, view};

#[component]
fn example(cx: &mut Scope<'_>) -> Node {
    let presented = use_state(|| false);
    let toggle = on_press(|e| presented.update(e, |value| !value));
    let spec = WindowSpec::new("Project inspector", "inspector", 520, 370).custom_chrome(true);

    let window = if *presented.get() {
        view! {
            <Dialog id={GlobalId::new(36)} title={spec.title} on_dismiss={toggle}>
                <Text text={format!("{} × {} · /{}", spec.width, spec.height, spec.route)}/>
            </Dialog>
        }
    } else {
        view! { <Spacer/> }
    };
    view! {
        <Column background_role={ColorRole::Surface} padding={9.0}>
            <Button key={toggle} action={toggle} label="WindowSpec preview"/>
            {window}
        </Column>
    }
}
```

## Rust API

### Host und Fenster

- [`Application`](/api/rust/ffcrate/desktop/struct.Application.html) Startet und verwaltet native Fenster und Befehle.
- [`WindowSpec`](/api/rust/ffcrate/struct.WindowSpec.html) Gibt die Route, die Größe und das Design des Fensters an.
- [`WindowCommand`](/api/rust/ffcrate/enum.WindowCommand.html) Anwendungssystem Befehle und Fenster.
- [`WindowControl`](/api/rust/ffcrate/enum.WindowControl.html) - Die Aktion des Systemdesign-Buttons.

### Systemdienste

- [`MenuBarExtra`](/api/rust/ffcrate/desktop/struct.MenuBarExtra.html) - Statuselement und Pop-up-Panel.
- [`Worker`](/api/rust/ffcrate/desktop/struct.Worker.html) - Hintergrund periodische Arbeit.
- [`FileDialog`](/api/rust/ffcrate/struct.FileDialog.html) Systemeinstellungen für die Dateiauswahl.

## Beschränkungen

- Die Teams AppKit und Win32 erfüllen natürliche Host. Geometrie und Ausrichtung Scene können im Vorfeld Canvas-Vorblick angesehen werden.
