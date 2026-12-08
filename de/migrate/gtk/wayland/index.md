# Wayland / Linux Desktop → FFCrate

APIs und Standards · Sie müssen hinzufügen

## API-Zuordnung

| Im Originalentwurf | Im FFCrate |
| --- | --- |
| `wl_surface, xdg_toplevel, configure` | Eigener Hostadapter, Windows / macOS Host |
| `wl_seat, text-input, pointer` | Grenze zwischen Events und WindowCommand |

## Funktion portieren

Bestimmen Sie, ob Sie natives Linux benötigen. Während Sie den vorherigen GTK/Qt/winit-Host speichern oder das FFCrate-Web verwenden. Installieren Sie für den neuen Host ein Compositor-API-, Zwischenablage-, IME- und Desktop-Portal.

### Oberfläche und Konfiguration

Bei Wayland lassen Sie die Plattformschicht, bis der gewünschte Host erscheint und überprüft wird. Vereinbarte Skalierung, Größenänderung und Oberflächenlebenszyklus.

`desktop.rs`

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

**Änderungen überprüfen**

Erfahrung gemischte DPI und Vollbildwechsel.

[Referenz zum Beispiel](/de/libraries/desktop/)

### Eingabe, Sitz und Zusammensetzung

Konvertieren von Input-Ereignissen und IME-Requests in Szenenprotokoll: Der Host ist für Drag, Fokus, Eingabe und Freigabe der Oberfläche verantwortlich.

`host_command.rs`

```rust
enum Command {
    OpenOrder(u64),
    Cancel,
}

fn decode(name: &str, payload: &str) -> Option<Command> {
    match name {
        "open-order" => Some(Command::OpenOrder(payload.parse().ok()?)),
        "cancel" if payload.is_empty() => Some(Command::Cancel),
        _ => None,
    }
}
```

**Änderungen überprüfen**

Überprüfen Sie den Tastaturlayout-Schalter und konzentrieren Sie sich auf das zweite Fenster.

## Ergebnis prüfen

Schauen Sie sich die fraktionierte Skalierung, das Kopieren, den Systemdialog, den Wayland-Fokus, den Bildschirmleser und mehrere Fenster an.

## Was FFCrate unterstützt

FFCrate verfügt über native Hosts macOS / Windows / iOS / Android. Linux erfordert ein separates Backend.

[FFCrate-Dokumentation](/de/libraries/desktop/) · [Primärquelle](https://wayland.freedesktop.org/docs/html/)
