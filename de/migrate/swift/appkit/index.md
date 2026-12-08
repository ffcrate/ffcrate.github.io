# AppKit → FFCrate

SDK · Benötigt einen Adapter

## API-Zuordnung

| Im Originalentwurf | Im FFCrate |
| --- | --- |
| `NSWindow, NSWindowController, NSMenu` | `WindowSpec, TitleBar, ContextMenu` |
| `target/action, becomeFirstResponder` | Ereignisaktion, ElementRef |

## Funktion portieren

Speichern Sie die Registerkarte, NSWindow und Menüs zum Host first.Redescribe the Node. Responder-Kette und übertragen Sie die Systembefehle nach der Überprüfung an Application/WindowCommand.

### Fenster, Symbolleiste und Menü

Zerlegen Sie das AppKit-Chrom und den Inhalt. Überprüfen Sie das native Menü, das Aktivierungsmodell und das Multifenster.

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

Verschieben Sie den Fokus zwischen den Fenstern und rufen Sie den Befehl aus dem Kontextmenü auf.

[Referenz zum Beispiel](/de/libraries/desktop/)

### Responder Chain und First Responder

Verknüpfen von Scoping-Aktionen mit dem Fenster. Fokus delegiert den Host an den Knotenschlüssel.

`use_element_ref.rs`

```rust
use ffcrate::{Node, component, hooks::Scope, view};

#[component]
fn form(cx: &mut Scope<'_>) -> Node {
    let field = use_element_ref();
    let focus = on_press(|event| {
        field.focus(event.commands);
        field.select_all(event.commands);
    });
    view! {
        <View class="gap-2">
            <Input reference={field} placeholder="Order code" />
            <Button action={focus} label="Select code" />
        </View>
    }
}
```

**Änderungen überprüfen**

Nachdem sich das untergeordnete Fenster geschlossen hat, kehrt der Fokus zum übergeordneten Fenster zurück.

[Referenz zum Beispiel](/de/libraries/hooks/#api)

## Ergebnis prüfen

Schauen Sie sich Cmd-Verknüpfungen, Drag-Typen, mehrere DPI-Bildschirme und Fensterschließung mit aktivem Systemdialog an.

## Was FFCrate unterstützt

NSView, Dokumentenworkflow und AppKit-Bindungen von Drittanbietern erfordern eine Bindung.

[FFCrate-Dokumentation](/de/libraries/desktop/) · [Primärquelle](https://developer.apple.com/documentation/appkit)
