# WinUI / Windows App SDK → FFCrate

SDK · Benötigt einen Adapter

8,662 GitHub · WinUI-Sterne ab 2026-12-04. [Indikatorquelle](https://github.com/microsoft/microsoft-ui-xaml)

## API-Zuordnung

| Im Originalentwurf | Im FFCrate |
| --- | --- |
| `AppWindow, TitleBar, DesktopWindowXamlSource` | WindowSpec und TitleBar |
| `DependencyProperty, AutomationPeer` | Knoten, Eigenschaften und semantische Aktionen |

## Funktion portieren

Verschieben Sie die notwendigen XAML-Steuerelemente und Handler in Szene. Speichern Sie AppInstance, MSIX, Benachrichtigungen und Plattform-HWND-Integrationen in einer gemeinsamen Bindung.

### Fenster und Chrom

Drag Region und Fensterbefehle übertragen. XAML Islands mit eigener Eingabe speichern Sie eine separate native Oberfläche.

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

Überprüfen Sie Drag & Drop und Zoom zwischen den Displays.

[Referenz zum Beispiel](/de/libraries/desktop/)

### Steuerung und AutomationPeer

Geben Sie den Namen, die Rolle und den entsprechenden Befehl des FFCrate an. Obligatorische Fokusbereichsoperationen werden über ElementRef durchgeführt.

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

Überprüfen Sie den Narrator und fokussieren Sie nach dem Entfernen des Elements.

[Referenz zum Beispiel](/de/libraries/hooks/#api)

## Ergebnis prüfen

Überprüfen Sie Share Target und Deep Link bei Cold Start, Narrator, DPI, Full Screen Mode.

## Was FFCrate unterstützt

Windows-System-APIs verwenden Host-Bandaging. WinUI-Steuerelemente und XAML-Inseln werden nicht importiert.

[FFCrate-Dokumentation](/de/libraries/desktop/) · [Primärquelle](https://learn.microsoft.com/en-us/windows/apps/winui/)
